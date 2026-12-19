# Fabric Development Library: full source code

Companion to Fabric_Library_Full_Project_Guide.md. To rebuild, save each block to the path in its heading.
Create empty __init__.py files where a heading says the file is empty.

## .env.example

````
DATABASE_URL=postgresql+psycopg://fabric_user:CHANGE_ME@localhost:5432/fabric_library
STORAGE_DIR=storage_data
````

## .gitignore

````
.env
__pycache__/
storage_data/
.streamlit/secrets.toml
````

## .python-version

````
3.13
````

## .streamlit/config.toml

````toml
[theme]
primaryColor = "#1F4E79"
[client]
showErrorDetails = false
toolbarMode = "minimal"
[browser]
gatherUsageStats = false
[server]
maxUploadSize = 10
````

## alembic.ini

````ini
[alembic]
script_location = db/migrations
prepend_sys_path = .
path_separator = os
````

## app.py

````python
import streamlit as st
from sqlalchemy.exc import SQLAlchemyError

from auth.permissions import can
from services.users import UserError, authenticate, get_user

st.set_page_config(page_title="Interstoff Fabric Library", page_icon="🧵", layout="wide")


def login_page():
    _, middle, _ = st.columns([1, 1.2, 1])
    with middle:
        st.title("Interstoff Digital Fabric Development Library")
        with st.form("login"):
            email = st.text_input("Email")
            password = st.text_input("Password", type="password")
            if st.form_submit_button("Log in", type="primary", width="stretch"):
                try:
                    user = authenticate(email, password)
                except UserError as e:
                    st.error(str(e))
                else:
                    if user:
                        st.session_state.user_id = user.id
                        st.rerun()
                    st.error("Wrong email or password.")


def main():
    # Re-read the user every run so deactivation or a role change applies at once.
    user = get_user(st.session_state.user_id) if "user_id" in st.session_state else None
    if not user or not user.is_active:
        # Drop only our own key: clearing everything would erase the login form input.
        st.session_state.pop("user_id", None)
        st.navigation([st.Page(login_page, title="Log in")], position="hidden").run()
        return
    st.session_state.user = user
    pages = [st.Page("pages/dashboard.py", title="Dashboard", default=True),
             st.Page("pages/library.py", title="Fabric Library"),
             st.Page("pages/approvals.py", title="Approvals"),
             st.Page("pages/testing.py", title="Testing"),
             st.Page("pages/search.py", title="Smart Search"),
             st.Page("pages/account.py", title="My Account")]
    if can(user.role, "import"):
        pages.append(st.Page("pages/import_export.py", title="Excel Import"))
    if can(user.role, "manage_users"):
        pages.append(st.Page("pages/admin.py", title="Admin"))
    page = st.navigation(pages)
    st.sidebar.caption(f"{user.name} · {user.role}")
    if st.sidebar.button("Log out"):
        st.session_state.clear()
        st.rerun()
    page.run()


try:
    main()
except (SQLAlchemyError, RuntimeError):
    import logging
    logging.exception("Database or configuration error")
    st.error("The database is not available. Ask the Admin to check the connection and setup.")
````

## auth/__init__.py

(empty file)

## auth/permissions.py

````python
"""Single source for the role matrix in the approved design."""
ADMIN, MANAGER, ENGINEER = "Admin", "R&D Manager", "R&D Engineer"
ALL = {ADMIN, MANAGER, ENGINEER}

PERMISSIONS = {
    "manage_users": {ADMIN},
    "manage_backups": {ADMIN},
    "add_records": ALL,
    "edit_any_draft": {ADMIN, MANAGER},
    "update_status": {ADMIN, MANAGER},
    "delete_any": {ADMIN, MANAGER},
    "restore": {ADMIN},
    "export": {ADMIN, MANAGER},
    "import": {ADMIN, MANAGER},
}


def can(role: str, permission: str) -> bool:
    return role in PERMISSIONS[permission]


def can_edit_revision(role: str, user_id: int, developer_id: int, is_locked: bool) -> bool:
    if is_locked:
        return False
    return can(role, "edit_any_draft") or (role == ENGINEER and user_id == developer_id)
````

## auth/security.py

````python
import bcrypt


def password_problem(password: str) -> str | None:
    if len(password) < 8:
        return "Password must be at least 8 characters."
    if len(password.encode()) > 72:
        return "Password is too long (72 bytes maximum)."
    if password.isalpha() or password.isdigit():
        return "Password must mix letters with numbers or symbols."
    return None


def hash_password(password: str) -> str:
    problem = password_problem(password)
    if problem:
        raise ValueError(problem)
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()


def verify_password(password: str, hashed: str) -> bool:
    if len(password.encode()) > 72:
        return False
    return bcrypt.checkpw(password.encode(), hashed.encode())
````

## components/__init__.py

(empty file)

## components/approval_views.py

````python
from datetime import date

import pandas as pd
import streamlit as st

from auth.permissions import can
from services import approvals
from services.fabrics import FabricError

HIDDEN = ["id", "fabric_id", "removed"]


def table(rows, drop=()):
    frame = pd.DataFrame(rows).drop(columns=HIDDEN + list(drop))
    st.dataframe(frame, hide_index=True, width="stretch", column_config={
        "Submitted": st.column_config.DateColumn(format="DD/MM/YYYY"),
        "Decided": st.column_config.DateColumn(format="DD/MM/YYYY")})


def decision_panel(user, rows, rerun, key):
    """Manager/Admin actions on the given submissions."""
    if not can(user.role, "update_status"):
        return
    wanted = [r for r in rows if r["Status"] == "Pending" or user.role == "Admin"]
    if not wanted:
        return
    by_id = {r["id"]: r for r in wanted}
    chosen = st.selectbox("Update a submission", list(by_id), key=f"pick{key}", format_func=lambda i:
                          f"{by_id[i]['Fabric ID']} Rev {by_id[i]['Rev']} · {by_id[i]['Sample']} · "
                          f"{by_id[i]['Submitted']:%d/%m/%Y} · {by_id[i]['Status']}")
    row = by_id[chosen]
    try:
        if row["Status"] != "Pending":
            if st.button("Reopen decision", key=f"reopen{key}"):
                approvals.reopen(user.id, chosen)
                rerun("Decision reopened. The submission is Pending again.")
            return
        with st.form(f"decide{key}{chosen}"):
            a, b = st.columns(2)
            status = a.selectbox("Buyer decision", approvals.DECISIONS, index=None,
                                 placeholder="Select")
            on = b.date_input("Decision date", date.today(), min_value=row["Submitted"],
                              max_value=date.today(), format="DD/MM/YYYY")
            comment = st.text_area("Buyer comment (required for Rejected or Resubmit)")
            if st.form_submit_button("Save decision", type="primary"):
                approvals.decide(user.id, chosen, status, on, comment)
                rerun("Decision saved.")
        with st.popover("Remove wrong entry"):
            st.write("Hides this pending submission. The revision stays locked.")
            if st.button("Yes, remove", key=f"remove{key}{chosen}"):
                approvals.remove(user.id, chosen)
                rerun("Submission removed.")
    except FabricError as e:
        st.error(str(e))


def fabric_tab(user, fabric, history, rerun):
    rows = approvals.list_submissions(fabric["id"])
    if rows:
        table(rows, ["Fabric ID", "Buyer", "Fabric Name"])
    else:
        st.info("Not submitted to the buyer yet.")
    if fabric["is_deleted"]:
        return
    by_no = {r["rev_no"]: r for r in history}
    with st.expander("+ New submission"):
        rev_no = st.selectbox("Revision", list(by_no)[::-1], key=f"subrev{fabric['id']}")
        rev = by_no[rev_no]
        if not rev["is_locked"]:
            st.warning("Submitting locks this revision. Enter specification and wash results first.")
            if not rev["wash"]:
                st.warning("No wash results are entered for this revision.")
        with st.form(f"submit{fabric['id']}_{rev_no}"):
            sample = st.selectbox("Sample type", approvals.SAMPLE_TYPES, index=None,
                                  placeholder="Select")
            on = st.date_input("Submission date", date.today(), min_value=rev["rev_date"],
                               max_value=date.today(), format="DD/MM/YYYY")
            if st.form_submit_button("Record submission", type="primary"):
                try:
                    approvals.submit(user.id, fabric["id"], rev_no, sample, on)
                    rerun("Submission recorded.")
                except FabricError as e:
                    st.error(str(e))
    decision_panel(user, rows, rerun, f"f{fabric['id']}")
````

## components/revision_views.py

````python
"""Specification, history and comparison tabs on the fabric detail page."""
from datetime import date

import pandas as pd
import streamlit as st

from services import revisions as service
from services.fabrics import FabricError

PROCESS_LABELS = {k: service.LABELS[k] for k in service.PROCESS}


def _num(value):
    return None if value is None else float(value)


def _show(value):
    return "Not entered" if value is None else f"{float(value):g}"


def specification(user, fabric, latest, can_edit, rerun):
    st.markdown("**Yarn-wise composition**")
    st.dataframe(pd.DataFrame(latest["yarns"]).rename(columns={
        "yarn_count": "Yarn Count", "count_system": "Count System", "fibre": "Fibre",
        "percentage": "%", "stitch_length": "Yarn SL (mm)"}), hide_index=True, width="stretch")
    st.markdown("**Knitting and machine parameters**")
    keys = ("construction", "machine_gauge", "machine_dia", "stitch_length")
    st.table(pd.DataFrame({"Parameter": [service.LABELS[k] for k in keys],
                           "Value": [service._text(latest[k]) for k in keys]}).set_index("Parameter"))
    st.markdown("**Process**")
    for key, label in PROCESS_LABELS.items():
        st.caption(label)
        st.text(latest[key] or "Not entered")
    st.markdown("**Before wash vs after wash**")
    rows = []
    for name, (unit, has_before, *_) in service.WASH.items():
        before, after = latest["wash"].get(name, (None, None))
        change = ""
        if has_before and before is not None and after is not None:
            change = f"{after - before:+g}"
            if before:
                change += f" ({(after - before) / before * 100:+.1f}%)"
        rows.append({"Parameter": name, "Unit": unit,
                     "Before wash": _show(before) if has_before else "-",
                     "After wash": _show(after), "Change": change})
    st.dataframe(pd.DataFrame(rows), hide_index=True, width="stretch")
    st.caption("Shrinkage: enter a negative value for shrinkage, positive for extension.")

    if not can_edit:
        return
    with st.expander("Edit process and wash results"):
        with st.form(f"spec{fabric['id']}_{latest['rev_no']}"):
            process = {key: st.text_area(label, latest[key] or "")
                       for key, label in PROCESS_LABELS.items()}
            wash = {}
            for name, (unit, has_before, *_) in service.WASH.items():
                before, after = latest["wash"].get(name, (None, None))
                a, b = st.columns(2)
                new_before = None
                if has_before:
                    new_before = a.number_input(f"{name} before wash ({unit})", value=_num(before))
                new_after = b.number_input(f"{name} after wash ({unit})", value=_num(after))
                wash[name] = (new_before, new_after)
            if st.form_submit_button("Save specification", type="primary"):
                try:
                    service.save_specification(user.id, fabric["id"], latest["rev_no"], process, wash)
                    rerun("Specification saved.")
                except FabricError as e:
                    st.error(str(e))


def history(user, fabric, revisions, rerun):
    latest = revisions[-1]
    with st.expander("+ New revision"):
        st.caption(f"Copies Rev {latest['rev_no']} into a new draft and locks Rev {latest['rev_no']}. "
                   "Then change the values with Edit. Wash results are entered fresh.")
        with st.form(f"newrev{fabric['id']}_{latest['rev_no']}"):
            note = st.text_area("What is changing and why? *")
            on = st.date_input("Revision date *", date.today(), min_value=latest["rev_date"],
                               max_value=date.today(), format="DD/MM/YYYY")
            if st.form_submit_button("Create revision", type="primary"):
                try:
                    new = service.create_revision(user.id, fabric["id"], latest["rev_no"], note, on)
                    rerun(f"Revision {new} created. Now update its values.")
                except FabricError as e:
                    st.error(str(e))
    st.markdown("**Timeline** (newest first)")
    for r in reversed(revisions):
        with st.container(border=True):
            state = "Locked" if r["is_locked"] else "Draft"
            st.markdown(f"**Rev {r['rev_no']}** · {r['rev_date']:%d/%m/%Y} · "
                        f"{r['developer']} · {state}")
            st.text(r["change_note"] or "")
            st.caption(f"{r['construction']} · {r['gsm']} GSM · {r['finished_width']} inch")


def comparison(fabric, revisions):
    if len(revisions) < 2:
        st.info("Comparison needs at least two revisions.")
        return
    numbers = [r["rev_no"] for r in revisions]
    by_no = {r["rev_no"]: r for r in revisions}
    a, b = st.columns(2)
    old = a.selectbox("Compare revision", numbers, index=len(numbers) - 2,
                      key=f"cmp_a{fabric['id']}_{len(numbers)}")
    new = b.selectbox("With revision", numbers, index=len(numbers) - 1,
                      key=f"cmp_b{fabric['id']}_{len(numbers)}")
    if old == new:
        st.info("Select two different revisions.")
        return
    rows = pd.DataFrame(service.compare(by_no[old], by_no[new]))
    if st.checkbox("Show only changes", key=f"only{fabric['id']}"):
        rows = rows[rows["Changed"] == "Yes"]
    st.dataframe(rows, hide_index=True, width="stretch", height="content")
````

## components/test_views.py

````python
from datetime import date

import pandas as pd
import streamlit as st

from auth.permissions import can
from services import testing
from services.fabrics import FabricError
from storage import files


def table(rows, drop=()):
    frame = pd.DataFrame(rows)
    frame["Report"] = ["Yes" if r else "" for r in frame["reports"]]
    frame = frame.drop(columns=["id", "reports", "removed", *drop])
    st.dataframe(frame, hide_index=True, width="stretch", column_config={
        "Date": st.column_config.DateColumn(format="DD/MM/YYYY")})


def record_actions(user, rows, rerun, key):
    by_id = {r["id"]: r for r in rows}
    chosen = st.selectbox("Open a test record", list(by_id), key=f"test{key}", format_func=lambda i:
                          f"{by_id[i]['Fabric ID']} Rev {by_id[i]['Rev']} · {by_id[i]['Test']} · "
                          f"{by_id[i]['Date']:%d/%m/%Y}" + (" · removed" if by_id[i]["removed"] else ""))
    row = by_id[chosen]
    for name, storage_key in row["reports"]:
        content = files.load(storage_key)
        if content:
            st.download_button(f"Download {name}", content, file_name=name, key=f"dl{key}{storage_key}")
        else:
            st.warning(f"File missing on the server: {name}")
    try:
        if row["removed"]:
            if can(user.role, "restore") and st.button("Restore record", key=f"res{key}"):
                testing.set_removed(user.id, chosen, False)
                rerun("Test record restored.")
            return
        with st.form(f"rep{key}{chosen}", clear_on_submit=True):
            upload = st.file_uploader("Attach laboratory report (PDF, JPG or PNG)",
                                      type=["pdf", "jpg", "jpeg", "png"])
            if st.form_submit_button("Upload report"):
                testing.attach_report(user.id, chosen, upload.getvalue() if upload else None)
                rerun("Report uploaded.")
        if can(user.role, "delete_any"):
            with st.popover("Remove wrong entry"):
                st.write("Hides this record. An Admin can restore it.")
                if st.button("Yes, remove", key=f"rm{key}{chosen}"):
                    testing.set_removed(user.id, chosen, True)
                    rerun("Test record removed.")
    except FabricError as e:
        st.error(str(e))


def fabric_tab(user, fabric, history, rerun):
    admin = user.role == "Admin" and st.toggle("Show removed records", key=f"rmv{fabric['id']}")
    rows = testing.list_tests(fabric["id"], include_removed=admin)
    if rows:
        table(rows, ["Fabric ID", "Buyer"])
    else:
        st.info("No test records yet.")
    if fabric["is_deleted"]:
        return
    by_no = {r["rev_no"]: r for r in history}
    with st.expander("+ Add test result"):
        a, b, c = st.columns(3)
        rev_no = a.selectbox("Revision", list(by_no)[::-1], key=f"trev{fabric['id']}")
        kind = b.selectbox("Test", list(testing.TESTS), key=f"tkind{fabric['id']}")
        unit = c.selectbox("Unit", testing.TESTS[kind][0], key=f"tunit{fabric['id']}{kind}")
        with st.form(f"addtest{fabric['id']}{rev_no}{kind}", clear_on_submit=False):
            a, b, c = st.columns(3)
            result = a.number_input("Result *", value=None, format="%.2f")
            low = b.number_input("Buyer minimum", value=None, format="%.2f")
            high = c.number_input("Buyer maximum", value=None, format="%.2f")
            a, b, c = st.columns(3)
            method = a.text_input("Test method", placeholder="Buyer's method reference")
            lab = b.text_input("Laboratory")
            on = c.date_input("Testing date *", date.today(), min_value=by_no[rev_no]["rev_date"],
                              max_value=date.today(), format="DD/MM/YYYY")
            upload = st.file_uploader("Laboratory report (PDF, JPG or PNG)",
                                      type=["pdf", "jpg", "jpeg", "png"])
            st.caption("Pass/Fail is calculated only from the minimum and maximum you enter.")
            if st.form_submit_button("Save result", type="primary"):
                try:
                    testing.add_test(user.id, fabric["id"], rev_no, {
                        "test_type": kind, "unit": unit, "result": result, "min_req": low,
                        "max_req": high, "method": method, "lab": lab, "test_date": on},
                        upload.getvalue() if upload else None)
                    rerun("Test result saved.")
                except FabricError as e:
                    st.error(str(e))
    if rows:
        record_actions(user, rows, rerun, f"f{fabric['id']}")
````

## config/__init__.py

(empty file)

## config/settings.py

````python
import os
from dotenv import load_dotenv

load_dotenv()


def database_url() -> str:
    url = os.getenv("DATABASE_URL", "").strip()
    if not url:
        raise RuntimeError("DATABASE_URL is not set. Copy .env.example to .env and edit it.")
    # Hosting providers give postgres:// URLs; SQLAlchemy needs the psycopg driver name.
    for prefix in ("postgres://", "postgresql://"):
        if url.startswith(prefix):
            return "postgresql+psycopg://" + url[len(prefix):]
    return url


def storage_dir() -> str:
    """Private folder for uploaded files. Include it in backups."""
    return os.getenv("STORAGE_DIR", "storage_data")
````

## db/__init__.py

(empty file)

## db/audit.py

````python
"""Writes an audit_log row for every create, edit, delete and restore."""
from sqlalchemy import event, insert, inspect
from sqlalchemy.orm import Session

from db.models import AuditLog, BackupLog


def _action(obj, default):
    state = inspect(obj)
    if default == "edit" and "is_deleted" in state.attrs.keys():
        history = state.attrs.is_deleted.history
        if history.has_changes():
            return "delete" if obj.is_deleted else "restore"
    return default


@event.listens_for(Session, "after_flush")
def record_changes(session, _ctx):
    rows = []
    for objects, default in ((session.new, "create"), (session.dirty, "edit"),
                             (session.deleted, "delete")):
        for obj in objects:
            if isinstance(obj, (AuditLog, BackupLog)):
                continue
            if default == "edit" and not session.is_modified(obj, include_collections=False):
                continue
            rows.append({"user_id": session.info.get("user_id"), "action": _action(obj, default),
                         "table_name": obj.__tablename__, "record_id": obj.id})
    if rows:
        session.connection().execute(insert(AuditLog), rows)
````

## db/base.py

````python
from contextlib import contextmanager
from functools import lru_cache

from sqlalchemy import MetaData, create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

from config.settings import database_url


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention={
        "pk": "pk_%(table_name)s",
        "fk": "fk_%(table_name)s_%(column_0_name)s",
        "uq": "uq_%(table_name)s_%(column_0_N_name)s",
        "ck": "ck_%(table_name)s_%(constraint_name)s",
        "ix": "ix_%(table_name)s_%(column_0_name)s",
    })


@lru_cache
def get_engine():
    return create_engine(database_url(), pool_pre_ping=True)


@contextmanager
def session_scope(user_id: int | None = None):
    """One transaction: commit on success, roll back on any error."""
    from db import audit  # noqa: F401  (registers the audit listener)

    session = sessionmaker(get_engine(), expire_on_commit=False)()
    session.info["user_id"] = user_id
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
````

## db/guards.py

````python
"""PostgreSQL triggers: a locked revision and its yarn/wash rows cannot be changed."""
GUARD_SQL = [
    """
CREATE FUNCTION guard_locked_revision() RETURNS trigger AS $$
BEGIN
  IF OLD.is_locked THEN
    RAISE EXCEPTION 'Revision is locked. Create a new revision instead.';
  END IF;
  IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql
""",
    """
CREATE TRIGGER trg_revision_lock BEFORE UPDATE OR DELETE ON fabric_revisions
FOR EACH ROW EXECUTE FUNCTION guard_locked_revision()
""",
    """
CREATE FUNCTION guard_locked_child() RETURNS trigger AS $$
BEGIN
  IF TG_OP <> 'INSERT' AND EXISTS
     (SELECT 1 FROM fabric_revisions WHERE id = OLD.revision_id AND is_locked) THEN
    RAISE EXCEPTION 'Revision is locked. Create a new revision instead.';
  END IF;
  IF TG_OP <> 'DELETE' AND EXISTS
     (SELECT 1 FROM fabric_revisions WHERE id = NEW.revision_id AND is_locked) THEN
    RAISE EXCEPTION 'Revision is locked. Create a new revision instead.';
  END IF;
  IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql
""",
] + [
    f"""CREATE TRIGGER trg_{t}_lock BEFORE INSERT OR UPDATE OR DELETE ON {t}
FOR EACH ROW EXECUTE FUNCTION guard_locked_child()""" for t in ("fabric_yarns", "wash_results")
]
````

## db/migrations/env.py

````python
from alembic import context

import db.models  # noqa: F401
from db.base import Base, get_engine

with get_engine().connect() as connection:
    context.configure(connection=connection, target_metadata=Base.metadata)
    with context.begin_transaction():
        context.run_migrations()
````

## db/migrations/script.py.mako

````
"""${message}"""
from alembic import op
import sqlalchemy as sa

revision = ${repr(up_revision)}
down_revision = ${repr(down_revision)}


def upgrade():
    ${upgrades if upgrades else "pass"}


def downgrade():
    ${downgrades if downgrades else "pass"}
````

## db/migrations/versions/0001_initial_schema.py

````python
"""initial schema"""
from alembic import op
import sqlalchemy as sa

from db.guards import GUARD_SQL

revision = '0001'
down_revision = None


def upgrade():
    # ### commands auto generated by Alembic - please adjust! ###
    op.create_table('backups_log',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('run_at', sa.DateTime(), server_default=sa.text('now()'), nullable=False),
    sa.Column('result', sa.String(length=20), nullable=False),
    sa.Column('file_key', sa.String(length=300), nullable=True),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_backups_log'))
    )
    op.create_table('buyers',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('name', sa.String(length=100), nullable=False),
    sa.Column('is_active', sa.Boolean(), nullable=False),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_buyers')),
    sa.UniqueConstraint('name', name=op.f('uq_buyers_name'))
    )
    op.create_table('users',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('name', sa.String(length=100), nullable=False),
    sa.Column('email', sa.String(length=150), nullable=False),
    sa.Column('password_hash', sa.String(length=100), nullable=False),
    sa.Column('role', sa.String(length=20), nullable=False),
    sa.Column('is_active', sa.Boolean(), nullable=False),
    sa.CheckConstraint("role IN ('Admin','R&D Manager','R&D Engineer')", name=op.f('ck_users_role')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_users')),
    sa.UniqueConstraint('email', name=op.f('uq_users_email'))
    )
    op.create_table('audit_log',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('user_id', sa.Integer(), nullable=True),
    sa.Column('action', sa.String(length=10), nullable=False),
    sa.Column('table_name', sa.String(length=40), nullable=False),
    sa.Column('record_id', sa.Integer(), nullable=False),
    sa.Column('changed_at', sa.DateTime(), server_default=sa.text('now()'), nullable=False),
    sa.ForeignKeyConstraint(['user_id'], ['users.id'], name=op.f('fk_audit_log_user_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_audit_log'))
    )
    op.create_table('fabrics',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('fabric_code', sa.String(length=20), nullable=False),
    sa.Column('buyer_id', sa.Integer(), nullable=False),
    sa.Column('buyer_holder', sa.String(length=100), nullable=False),
    sa.Column('fabric_name', sa.String(length=150), nullable=False),
    sa.Column('fabric_type', sa.String(length=10), nullable=False),
    sa.Column('is_deleted', sa.Boolean(), nullable=False),
    sa.CheckConstraint("fabric_type IN ('Solid','AOP','YD')", name=op.f('ck_fabrics_fabric_type')),
    sa.ForeignKeyConstraint(['buyer_id'], ['buyers.id'], name=op.f('fk_fabrics_buyer_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_fabrics')),
    sa.UniqueConstraint('fabric_code', name=op.f('uq_fabrics_fabric_code'))
    )
    op.create_index(op.f('ix_fabrics_buyer_id'), 'fabrics', ['buyer_id'], unique=False)
    op.create_table('fabric_revisions',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('fabric_id', sa.Integer(), nullable=False),
    sa.Column('rev_no', sa.Integer(), nullable=False),
    sa.Column('developer_id', sa.Integer(), nullable=False),
    sa.Column('rev_date', sa.Date(), nullable=False),
    sa.Column('change_note', sa.Text(), nullable=True),
    sa.Column('construction', sa.String(length=100), nullable=False),
    sa.Column('composition', sa.String(length=200), nullable=False),
    sa.Column('gsm', sa.Integer(), nullable=False),
    sa.Column('finished_width', sa.Numeric(precision=6, scale=2), nullable=False),
    sa.Column('machine_gauge', sa.Integer(), nullable=True),
    sa.Column('machine_dia', sa.Integer(), nullable=True),
    sa.Column('stitch_length', sa.Numeric(precision=5, scale=2), nullable=True),
    sa.Column('dyeing_process', sa.Text(), nullable=True),
    sa.Column('finishing_route', sa.Text(), nullable=True),
    sa.Column('chemical_refs', sa.Text(), nullable=True),
    sa.Column('is_locked', sa.Boolean(), nullable=False),
    sa.CheckConstraint('finished_width > 0', name=op.f('ck_fabric_revisions_width')),
    sa.CheckConstraint('gsm > 0', name=op.f('ck_fabric_revisions_gsm')),
    sa.CheckConstraint('rev_no >= 0', name=op.f('ck_fabric_revisions_rev_no')),
    sa.CheckConstraint('stitch_length > 0', name=op.f('ck_fabric_revisions_stitch_length')),
    sa.ForeignKeyConstraint(['developer_id'], ['users.id'], name=op.f('fk_fabric_revisions_developer_id')),
    sa.ForeignKeyConstraint(['fabric_id'], ['fabrics.id'], name=op.f('fk_fabric_revisions_fabric_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_fabric_revisions')),
    sa.UniqueConstraint('fabric_id', 'rev_no', name=op.f('uq_fabric_revisions_fabric_id_rev_no'))
    )
    op.create_index(op.f('ix_fabric_revisions_construction'), 'fabric_revisions', ['construction'], unique=False)
    op.create_index(op.f('ix_fabric_revisions_fabric_id'), 'fabric_revisions', ['fabric_id'], unique=False)
    op.create_table('bulk_orders',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('revision_id', sa.Integer(), nullable=False),
    sa.Column('order_ref', sa.String(length=60), nullable=False),
    sa.Column('first_production_date', sa.Date(), nullable=True),
    sa.Column('status', sa.String(length=30), nullable=False),
    sa.Column('gsm', sa.Integer(), nullable=True),
    sa.Column('finished_width', sa.Numeric(precision=6, scale=2), nullable=True),
    sa.Column('stitch_length', sa.Numeric(precision=5, scale=2), nullable=True),
    sa.Column('shrinkage_l', sa.Numeric(precision=5, scale=2), nullable=True),
    sa.Column('shrinkage_w', sa.Numeric(precision=5, scale=2), nullable=True),
    sa.Column('spirality', sa.Numeric(precision=5, scale=2), nullable=True),
    sa.ForeignKeyConstraint(['revision_id'], ['fabric_revisions.id'], name=op.f('fk_bulk_orders_revision_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_bulk_orders')),
    sa.UniqueConstraint('order_ref', name=op.f('uq_bulk_orders_order_ref'))
    )
    op.create_index(op.f('ix_bulk_orders_revision_id'), 'bulk_orders', ['revision_id'], unique=False)
    op.create_table('fabric_yarns',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('revision_id', sa.Integer(), nullable=False),
    sa.Column('yarn_count', sa.String(length=30), nullable=False),
    sa.Column('count_system', sa.String(length=10), nullable=False),
    sa.Column('fibre', sa.String(length=60), nullable=False),
    sa.Column('percentage', sa.Numeric(precision=5, scale=2), nullable=False),
    sa.Column('stitch_length', sa.Numeric(precision=5, scale=2), nullable=True),
    sa.CheckConstraint("count_system IN ('Ne','Denier')", name=op.f('ck_fabric_yarns_count_system')),
    sa.CheckConstraint('percentage > 0 AND percentage <= 100', name=op.f('ck_fabric_yarns_percentage')),
    sa.ForeignKeyConstraint(['revision_id'], ['fabric_revisions.id'], name=op.f('fk_fabric_yarns_revision_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_fabric_yarns'))
    )
    op.create_index(op.f('ix_fabric_yarns_revision_id'), 'fabric_yarns', ['revision_id'], unique=False)
    op.create_table('submissions',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('revision_id', sa.Integer(), nullable=False),
    sa.Column('sample_type', sa.String(length=40), nullable=False),
    sa.Column('submitted_on', sa.Date(), nullable=False),
    sa.Column('status', sa.String(length=10), nullable=False),
    sa.Column('buyer_comment', sa.Text(), nullable=True),
    sa.Column('decided_on', sa.Date(), nullable=True),
    sa.CheckConstraint("status IN ('Pending','Approved','Rejected','Resubmit')", name=op.f('ck_submissions_status')),
    sa.ForeignKeyConstraint(['revision_id'], ['fabric_revisions.id'], name=op.f('fk_submissions_revision_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_submissions'))
    )
    op.create_index(op.f('ix_submissions_revision_id'), 'submissions', ['revision_id'], unique=False)
    op.create_table('test_records',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('revision_id', sa.Integer(), nullable=False),
    sa.Column('test_type', sa.String(length=40), nullable=False),
    sa.Column('method', sa.String(length=60), nullable=True),
    sa.Column('result', sa.Numeric(precision=10, scale=2), nullable=False),
    sa.Column('unit', sa.String(length=15), nullable=False),
    sa.Column('min_req', sa.Numeric(precision=10, scale=2), nullable=True),
    sa.Column('max_req', sa.Numeric(precision=10, scale=2), nullable=True),
    sa.Column('verdict', sa.String(length=4), nullable=True),
    sa.Column('test_date', sa.Date(), nullable=False),
    sa.Column('lab', sa.String(length=100), nullable=True),
    sa.CheckConstraint("verdict IN ('Pass','Fail')", name=op.f('ck_test_records_verdict')),
    sa.ForeignKeyConstraint(['revision_id'], ['fabric_revisions.id'], name=op.f('fk_test_records_revision_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_test_records'))
    )
    op.create_index(op.f('ix_test_records_revision_id'), 'test_records', ['revision_id'], unique=False)
    op.create_table('wash_results',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('revision_id', sa.Integer(), nullable=False),
    sa.Column('parameter', sa.String(length=40), nullable=False),
    sa.Column('before_value', sa.Numeric(precision=8, scale=2), nullable=True),
    sa.Column('after_value', sa.Numeric(precision=8, scale=2), nullable=True),
    sa.Column('unit', sa.String(length=10), nullable=False),
    sa.ForeignKeyConstraint(['revision_id'], ['fabric_revisions.id'], name=op.f('fk_wash_results_revision_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_wash_results')),
    sa.UniqueConstraint('revision_id', 'parameter', name=op.f('uq_wash_results_revision_id_parameter'))
    )
    op.create_index(op.f('ix_wash_results_revision_id'), 'wash_results', ['revision_id'], unique=False)
    op.create_table('attachments',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('revision_id', sa.Integer(), nullable=False),
    sa.Column('test_id', sa.Integer(), nullable=True),
    sa.Column('kind', sa.String(length=20), nullable=False),
    sa.Column('file_name', sa.String(length=200), nullable=False),
    sa.Column('storage_key', sa.String(length=300), nullable=False),
    sa.ForeignKeyConstraint(['revision_id'], ['fabric_revisions.id'], name=op.f('fk_attachments_revision_id')),
    sa.ForeignKeyConstraint(['test_id'], ['test_records.id'], name=op.f('fk_attachments_test_id')),
    sa.PrimaryKeyConstraint('id', name=op.f('pk_attachments')),
    sa.UniqueConstraint('storage_key', name=op.f('uq_attachments_storage_key'))
    )
    op.create_index(op.f('ix_attachments_revision_id'), 'attachments', ['revision_id'], unique=False)
    # ### end Alembic commands ###

    for statement in GUARD_SQL:
        op.execute(statement)


def downgrade():
    # ### commands auto generated by Alembic - please adjust! ###
    op.drop_index(op.f('ix_attachments_revision_id'), table_name='attachments')
    op.drop_table('attachments')
    op.drop_index(op.f('ix_wash_results_revision_id'), table_name='wash_results')
    op.drop_table('wash_results')
    op.drop_index(op.f('ix_test_records_revision_id'), table_name='test_records')
    op.drop_table('test_records')
    op.drop_index(op.f('ix_submissions_revision_id'), table_name='submissions')
    op.drop_table('submissions')
    op.drop_index(op.f('ix_fabric_yarns_revision_id'), table_name='fabric_yarns')
    op.drop_table('fabric_yarns')
    op.drop_index(op.f('ix_bulk_orders_revision_id'), table_name='bulk_orders')
    op.drop_table('bulk_orders')
    op.drop_index(op.f('ix_fabric_revisions_fabric_id'), table_name='fabric_revisions')
    op.drop_index(op.f('ix_fabric_revisions_construction'), table_name='fabric_revisions')
    op.drop_table('fabric_revisions')
    op.drop_index(op.f('ix_fabrics_buyer_id'), table_name='fabrics')
    op.drop_table('fabrics')
    op.drop_table('audit_log')
    op.drop_table('users')
    op.drop_table('buyers')
    op.drop_table('backups_log')
    # ### end Alembic commands ###
    op.execute("DROP FUNCTION IF EXISTS guard_locked_revision")
    op.execute("DROP FUNCTION IF EXISTS guard_locked_child")
````

## db/migrations/versions/0002_soft_remove.py

````python
"""Allow mistaken submissions and test records to be hidden, not deleted."""
from alembic import op
import sqlalchemy as sa

revision = '0002'
down_revision = '0001'


def upgrade():
    for table in ("submissions", "test_records"):
        op.add_column(table, sa.Column("is_deleted", sa.Boolean(), nullable=False,
                                       server_default=sa.false()))


def downgrade():
    for table in ("submissions", "test_records"):
        op.drop_column(table, "is_deleted")
````

## db/models/__init__.py

````python
from .core import AuditLog, BackupLog, Buyer, User
from .fabric import Attachment, Fabric, FabricRevision, FabricYarn, WashResult
from .process import BulkOrder, Submission, TestRecord

__all__ = ["AuditLog", "BackupLog", "Buyer", "User", "Attachment", "Fabric", "FabricRevision",
           "FabricYarn", "WashResult", "BulkOrder", "Submission", "TestRecord"]
````

## db/models/core.py

````python
from datetime import datetime

from sqlalchemy import CheckConstraint, ForeignKey, String, func
from sqlalchemy.orm import Mapped, mapped_column

from db.base import Base

ROLES = ("Admin", "R&D Manager", "R&D Engineer")


class User(Base):
    __tablename__ = "users"
    __table_args__ = (CheckConstraint("role IN ('Admin','R&D Manager','R&D Engineer')", name="role"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(150), unique=True)
    password_hash: Mapped[str] = mapped_column(String(100))
    role: Mapped[str] = mapped_column(String(20))
    is_active: Mapped[bool] = mapped_column(default=True)


class Buyer(Base):
    __tablename__ = "buyers"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), unique=True)
    is_active: Mapped[bool] = mapped_column(default=True)


class AuditLog(Base):
    __tablename__ = "audit_log"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int | None] = mapped_column(ForeignKey("users.id"))
    action: Mapped[str] = mapped_column(String(10))
    table_name: Mapped[str] = mapped_column(String(40))
    record_id: Mapped[int]
    changed_at: Mapped[datetime] = mapped_column(server_default=func.now())


class BackupLog(Base):
    __tablename__ = "backups_log"
    id: Mapped[int] = mapped_column(primary_key=True)
    run_at: Mapped[datetime] = mapped_column(server_default=func.now())
    result: Mapped[str] = mapped_column(String(20))
    file_key: Mapped[str | None] = mapped_column(String(300))
````

## db/models/fabric.py

````python
from datetime import date
from decimal import Decimal

from sqlalchemy import CheckConstraint, ForeignKey, Numeric, String, Text, UniqueConstraint
from sqlalchemy.orm import Mapped, mapped_column, relationship

from db.base import Base


class Fabric(Base):
    __tablename__ = "fabrics"
    __table_args__ = (CheckConstraint("fabric_type IN ('Solid','AOP','YD')", name="fabric_type"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    fabric_code: Mapped[str] = mapped_column(String(20), unique=True)
    buyer_id: Mapped[int] = mapped_column(ForeignKey("buyers.id"), index=True)
    buyer_holder: Mapped[str] = mapped_column(String(100))
    fabric_name: Mapped[str] = mapped_column(String(150))
    fabric_type: Mapped[str] = mapped_column(String(10))
    is_deleted: Mapped[bool] = mapped_column(default=False)
    buyer = relationship("Buyer")
    revisions = relationship("FabricRevision", back_populates="fabric",
                             order_by="FabricRevision.rev_no")


class FabricRevision(Base):
    """Full technical snapshot. A change means a new row, never an overwrite."""
    __tablename__ = "fabric_revisions"
    __table_args__ = (
        UniqueConstraint("fabric_id", "rev_no"),
        CheckConstraint("rev_no >= 0", name="rev_no"),
        CheckConstraint("gsm > 0", name="gsm"),
        CheckConstraint("finished_width > 0", name="width"),
        CheckConstraint("stitch_length > 0", name="stitch_length"),
    )
    id: Mapped[int] = mapped_column(primary_key=True)
    fabric_id: Mapped[int] = mapped_column(ForeignKey("fabrics.id"), index=True)
    rev_no: Mapped[int]
    developer_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    rev_date: Mapped[date]
    change_note: Mapped[str | None] = mapped_column(Text)
    construction: Mapped[str] = mapped_column(String(100), index=True)
    composition: Mapped[str] = mapped_column(String(200))
    gsm: Mapped[int]                                                   # g/m2
    finished_width: Mapped[Decimal] = mapped_column(Numeric(6, 2))     # inch
    machine_gauge: Mapped[int | None]
    machine_dia: Mapped[int | None]                                    # inch
    stitch_length: Mapped[Decimal | None] = mapped_column(Numeric(5, 2))  # mm
    dyeing_process: Mapped[str | None] = mapped_column(Text)
    finishing_route: Mapped[str | None] = mapped_column(Text)
    chemical_refs: Mapped[str | None] = mapped_column(Text)
    is_locked: Mapped[bool] = mapped_column(default=False)
    fabric = relationship("Fabric", back_populates="revisions")
    developer = relationship("User")
    yarns = relationship("FabricYarn")
    wash_results = relationship("WashResult")


class FabricYarn(Base):
    __tablename__ = "fabric_yarns"
    __table_args__ = (
        CheckConstraint("percentage > 0 AND percentage <= 100", name="percentage"),
        CheckConstraint("count_system IN ('Ne','Denier')", name="count_system"),
    )
    id: Mapped[int] = mapped_column(primary_key=True)
    revision_id: Mapped[int] = mapped_column(ForeignKey("fabric_revisions.id"), index=True)
    yarn_count: Mapped[str] = mapped_column(String(30))
    count_system: Mapped[str] = mapped_column(String(10))
    fibre: Mapped[str] = mapped_column(String(60))
    percentage: Mapped[Decimal] = mapped_column(Numeric(5, 2))
    stitch_length: Mapped[Decimal | None] = mapped_column(Numeric(5, 2))


class WashResult(Base):
    __tablename__ = "wash_results"
    __table_args__ = (UniqueConstraint("revision_id", "parameter"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    revision_id: Mapped[int] = mapped_column(ForeignKey("fabric_revisions.id"), index=True)
    parameter: Mapped[str] = mapped_column(String(40))
    before_value: Mapped[Decimal | None] = mapped_column(Numeric(8, 2))
    after_value: Mapped[Decimal | None] = mapped_column(Numeric(8, 2))
    unit: Mapped[str] = mapped_column(String(10))


class Attachment(Base):
    __tablename__ = "attachments"
    id: Mapped[int] = mapped_column(primary_key=True)
    revision_id: Mapped[int] = mapped_column(ForeignKey("fabric_revisions.id"), index=True)
    test_id: Mapped[int | None] = mapped_column(ForeignKey("test_records.id"))
    kind: Mapped[str] = mapped_column(String(20))
    file_name: Mapped[str] = mapped_column(String(200))
    storage_key: Mapped[str] = mapped_column(String(300), unique=True)
````

## db/models/process.py

````python
from datetime import date
from decimal import Decimal

from sqlalchemy import CheckConstraint, ForeignKey, Numeric, String, Text, false
from sqlalchemy.orm import Mapped, mapped_column

from db.base import Base


class Submission(Base):
    __tablename__ = "submissions"
    __table_args__ = (CheckConstraint(
        "status IN ('Pending','Approved','Rejected','Resubmit')", name="status"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    revision_id: Mapped[int] = mapped_column(ForeignKey("fabric_revisions.id"), index=True)
    sample_type: Mapped[str] = mapped_column(String(40))
    submitted_on: Mapped[date]
    status: Mapped[str] = mapped_column(String(10), default="Pending")
    buyer_comment: Mapped[str | None] = mapped_column(Text)
    decided_on: Mapped[date | None]
    is_deleted: Mapped[bool] = mapped_column(default=False, server_default=false())


class TestRecord(Base):
    __tablename__ = "test_records"
    __table_args__ = (CheckConstraint("verdict IN ('Pass','Fail')", name="verdict"),)
    id: Mapped[int] = mapped_column(primary_key=True)
    revision_id: Mapped[int] = mapped_column(ForeignKey("fabric_revisions.id"), index=True)
    test_type: Mapped[str] = mapped_column(String(40))
    method: Mapped[str | None] = mapped_column(String(60))
    result: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    unit: Mapped[str] = mapped_column(String(15))
    min_req: Mapped[Decimal | None] = mapped_column(Numeric(10, 2))
    max_req: Mapped[Decimal | None] = mapped_column(Numeric(10, 2))
    verdict: Mapped[str | None] = mapped_column(String(4))
    test_date: Mapped[date]
    lab: Mapped[str | None] = mapped_column(String(100))
    is_deleted: Mapped[bool] = mapped_column(default=False, server_default=false())


class BulkOrder(Base):
    __tablename__ = "bulk_orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    revision_id: Mapped[int] = mapped_column(ForeignKey("fabric_revisions.id"), index=True)
    order_ref: Mapped[str] = mapped_column(String(60), unique=True)
    first_production_date: Mapped[date | None]
    status: Mapped[str] = mapped_column(String(30))
    gsm: Mapped[int | None]
    finished_width: Mapped[Decimal | None] = mapped_column(Numeric(6, 2))
    stitch_length: Mapped[Decimal | None] = mapped_column(Numeric(5, 2))
    shrinkage_l: Mapped[Decimal | None] = mapped_column(Numeric(5, 2))
    shrinkage_w: Mapped[Decimal | None] = mapped_column(Numeric(5, 2))
    spirality: Mapped[Decimal | None] = mapped_column(Numeric(5, 2))
````

## db/seed.py

````python
"""Load illustrative sample data:  python -m db.seed
Buyers, people and values are made up. Do not use them as technical standards."""
import secrets
from datetime import date

from sqlalchemy import select

from auth.security import hash_password
from db.base import session_scope
from db.models import (Buyer, BulkOrder, Fabric, FabricRevision, FabricYarn, Submission,
                       TestRecord, User, WashResult)
from services.fabrics import next_fabric_code

# name, type, construction, composition, gsm, width, gauge, dia, SL, yarns(count, system, fibre, %)
SAMPLES = [
    ("Basic Tee Jersey", "Solid", "Single Jersey", "100% Cotton", 160, 72, 24, 30, 2.70,
     [("30/1", "Ne", "Combed cotton", 100)]),
    ("Stretch Jersey", "Solid", "Lycra Single Jersey", "95% Cotton 5% Elastane", 180, 68, 24, 30, 2.90,
     [("30/1", "Ne", "Combed cotton", 95), ("20", "Denier", "Elastane", 5)]),
    ("Collar Rib", "Solid", "1x1 Rib", "95% Cotton 5% Elastane", 220, 48, 18, 34, 2.75,
     [("30/1", "Ne", "Combed cotton", 95), ("20", "Denier", "Elastane", 5)]),
    ("Polo Pique", "YD", "Single Pique", "100% Cotton", 200, 70, 24, 30, 2.65,
     [("26/1", "Ne", "Combed cotton", 100)]),
    ("Baby Interlock", "AOP", "Interlock", "100% Cotton", 210, 66, 24, 30, 1.50,
     [("40/1", "Ne", "Combed cotton", 100)]),
    ("Brushed Fleece", "Solid", "3-Thread Fleece", "60% Cotton 40% Polyester", 280, 72, 20, 30, 4.40,
     [("30/1", "Ne", "CVC 60/40 face", 55), ("10/1", "Ne", "CVC 60/40 fleece", 45)]),
]


def main():
    password = "Demo-" + secrets.token_urlsafe(9)
    with session_scope() as s:
        if s.scalar(select(Fabric.id).limit(1)):
            raise SystemExit("Fabrics already exist. Sample data was not added.")
        users = {}
        for name, email, role in [("Demo Admin", "admin@demo.example", "Admin"),
                                  ("Demo Manager", "manager@demo.example", "R&D Manager"),
                                  ("Demo Engineer", "engineer@demo.example", "R&D Engineer")]:
            users[role] = User(name=name, email=email, role=role,
                               password_hash=hash_password(password))
            s.add(users[role])
        buyers = [Buyer(name=f"Sample Buyer {x}") for x in "ABC"]
        s.add_all(buyers)
        s.flush()
        for i, (name, ftype, cons, comp, gsm, width, gauge, dia, sl, yarns) in enumerate(SAMPLES):
            fabric = Fabric(fabric_code=next_fabric_code(s, 2026), buyer_id=buyers[i % 3].id,
                            buyer_holder="Sample Merchandiser", fabric_name=name, fabric_type=ftype)
            s.add(fabric)
            s.flush()
            rev = FabricRevision(
                fabric_id=fabric.id, rev_no=0, developer_id=users["R&D Engineer"].id,
                rev_date=date(2026, 6 + i, 10), change_note="Initial development",
                construction=cons, composition=comp, gsm=gsm, finished_width=width,
                machine_gauge=gauge, machine_dia=dia, stitch_length=sl,
                dyeing_process="Sample dyeing process", finishing_route="Sample finishing route")
            s.add(rev)
            s.flush()
            s.add_all(FabricYarn(revision_id=rev.id, yarn_count=c, count_system=cs, fibre=f,
                                 percentage=p) for c, cs, f, p in yarns)
            s.add_all([
                WashResult(revision_id=rev.id, parameter="GSM", before_value=gsm,
                           after_value=gsm + 6, unit="g/m2"),
                WashResult(revision_id=rev.id, parameter="Shrinkage length", after_value=-4.5, unit="%"),
                WashResult(revision_id=rev.id, parameter="Shrinkage width", after_value=-4.0, unit="%"),
                TestRecord(revision_id=rev.id, test_type="GSM", result=gsm + 2, unit="g/m2",
                           min_req=round(gsm * 0.95), max_req=round(gsm * 1.05), verdict="Pass",
                           test_date=date(2026, 6 + i, 14), lab="Sample lab"),
            ])
            if i < 3:
                s.add(Submission(revision_id=rev.id, sample_type="Lab sample",
                                 submitted_on=date(2026, 6 + i, 18),
                                 status="Approved" if i < 2 else "Pending",
                                 decided_on=date(2026, 6 + i, 25) if i < 2 else None))
            if i == 0:
                s.add(BulkOrder(revision_id=rev.id, order_ref="SAMPLE-BULK-001", status="In production",
                                first_production_date=date(2026, 8, 3), gsm=163, finished_width=72,
                                stitch_length=2.70, shrinkage_l=-5.0, shrinkage_w=-4.5, spirality=3.0))
            if i < 3:  # submitted or in bulk: freeze the record
                s.flush()
                rev.is_locked = True
    print("Sample data added.\nLogins: admin@demo.example, manager@demo.example, "
          f"engineer@demo.example\nPassword (shown once): {password}")


if __name__ == "__main__":
    main()
````

## docs/DEPLOY.md

````markdown
# Live link toiri (Render cloud)

Shomoy: prothom bar pray 1 ghonta. Lagbe: company email, company card, GitHub ar Render account.
**Age company IT / management er approval nin**, karon buyer data company r baire thakbe (server: Singapore).

## Khoroch (13/12/2026 e dekha dam; card dewar age render.com/pricing mila nin)
| Item | US$ / mash |
|---|---|
| Web service, 512 MB | 7.00 |
| PostgreSQL, 256 MB | 6.00 |
| Database storage 1 GB | 0.30 |
| File disk 5 GB | 1.25 |
| **Mot (tax ar extra bandwidth bade)** | **~14.55** |

Free plan use korben na: free database 30 din por bondho hoy ar uploaded file muche jay.

## Step 1: Code GitHub e rakha
1. github.com e account khulun (2-factor on korun).
2. GitHub Desktop install kore sign in korun.
3. `fabric-library` folder extract korun.
4. GitHub Desktop: File > Add local repository > folder select > "create a repository" > Create.
5. Publish repository. **"Keep this code private" tick thakte hobe.**
`.env` ar `storage_data` upload hobe na (age thekei bad deya ache).

## Step 2: Render e deploy
1. render.com e account khulun, 2-factor on korun, card add korun.
2. New > Blueprint > GitHub connect kore apnar repository select korun.
3. Render `render.yaml` theke database, app ar disk dekhabe. Apply korun.
4. Status "Live" howa porjonto opekkha korun. Upore `https://....onrender.com` link pabben.

## Step 3: Prothom Admin
Web service > Shell tab:

    python -m scripts.create_admin

Kompokkhe 12 character er password din. **`db.seed` chalaben na** (demo data live e jabe na).

## Step 4: Chalu kora
1. Chrome e link khule Admin diye login.
2. Admin page e team er user add korun. Protijon prothom login e My Account theke password bodlaben.
3. Excel Import page theke template namiye purono data din. Age 5 ta row diye porikkha korun.

## Backup
| Ki | Kivabe | Koto din thake |
|---|---|---|
| Database | Render point-in-time recovery (nijei hoy) | 3 din (Hobby) |
| Uploaded file | Render disk snapshot (nijei hoy) | 7 din |
| Sob eksathe | Admin page > Download full backup | Jotodin apni rakhben |

**Proti shoptaho full backup namiye company server/PC te rakhun.**

## Restore porikkha (mashe ekbar, office PC te)
Notun khali database banan, `.env` e tar naam din, tarpor:

    python -m alembic upgrade head
    python -m scripts.restore fabric-backup-YYYY-MM-DD.zip

Kokhono live database e porikkha korben na. Restore shudhu khali database e hoy.
Live server e restore lagle: notun database ar disk e, Admin banano r **age**, backup file ta
`scp -s` diye upload kore Render Shell theke uporer restore command chalan (IT er shahajjo nin).

## Update
Notun file folder e copy korun > GitHub Desktop e Commit > Push. Render nijei deploy kore.
Deploy er somoy app koyek second bondho thake. Boro update er age full backup nin.

## Somossa hole
- Deploy fail: web service > Logs er shesh line gulo dekhun.
- "Database is not available": database status ar `DATABASE_URL` dekhun.
- Slow hole: Metrics e memory dekhun; dorkar hole boro plan nin.
````

## docs/INSTALL.md

````markdown
# Fabric Library: installation on one PC

## Need
- Python 3.11 or newer (tick "Add Python to PATH" on Windows)
- PostgreSQL 14 or newer (remember the password set during installation)

## Database (run once, in pgAdmin Query Tool or psql, as postgres)
    CREATE ROLE fabric_user LOGIN PASSWORD 'choose-a-strong-password';
    CREATE DATABASE fabric_library OWNER fabric_user;

## Application (run in the fabric-library folder)
Windows:

    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt
    copy .env.example .env

Linux or Mac: use `source .venv/bin/activate` and `cp .env.example .env`.

Edit `.env` and put your database password in place of CHANGE_ME.
If the password contains @ : / # or %, avoid those characters or URL-encode them.

    python -m alembic upgrade head

Then choose ONE:

- Demo with sample data:  `python -m db.seed`  (prints three logins and a one-time password)
- Real use, empty library:  `python -m scripts.create_admin`

Never load the demo accounts into the live database.

    python -m streamlit run app.py

Open http://localhost:8501 in Chrome.

This is for one PC or office testing. Do not expose it to the internet as it is.
The anywhere-access link needs HTTPS hosting, which is set up in the deployment stage.

## Tests (optional)
Create an EMPTY throwaway database. The tests wipe it, so never point them at real data.
Set `TEST_DATABASE_URL` to it run `pip install -r requirements-dev.txt`, then `python -m pytest`.

## Updating from Stage 2
Copy the new files over the old folder. Keep your `.env`. Run `pip install -r requirements.txt`
and restart the app. The database structure has not changed.
Swatch images are saved in `storage_data` (or `STORAGE_DIR`). Back this folder up with the database.

## Updating to Modules B and C
Copy the new files over the old folder, keep `.env` and `storage_data`, and restart the app.
No database change is needed.

## Updating to Modules D and E (database change)
1. Stop the app. Back up first: `pg_dump -Fc -f before_update.dump fabric_library`
   (add `-U postgres` if asked) and copy the `storage_data` folder.
2. Copy the new files over the old folder, keeping `.env` and `storage_data`.
3. Run `python -m alembic upgrade head`, then start the app.

## Updating to Module G
Copy the new files over the old folder and restart. No database change.
If you have not yet run the Modules D and E update, do that first.

## Updating to Module H
Copy the new files over the old folder, run `pip install -r requirements.txt`, then restart.
No database change. PDF reports print English text only (Bangla characters will not show).

Cloud deployment and backup: see `docs/DEPLOY.md`. Modules A to H need `python -m alembic upgrade head` once if you come from an older copy.
````

## pages/account.py

````python
import streamlit as st

from services.users import UserError, change_own_password

st.title("My Account")
with st.form("password", clear_on_submit=True):
    current = st.text_input("Current password", type="password")
    new = st.text_input("New password", type="password")
    again = st.text_input("Repeat new password", type="password")
    if st.form_submit_button("Change password"):
        if new != again:
            st.error("New passwords do not match.")
        else:
            try:
                change_own_password(st.session_state.user.id, current, new)
                st.success("Password changed.")
            except UserError as e:
                st.error(str(e))
````

## pages/admin.py

````python
from datetime import date

import streamlit as st

from auth.permissions import can
from db.models.core import ROLES
from services import backup
from services.users import UserError, create_user, list_users, update_user

me = st.session_state.user
if not can(me.role, "manage_users"):
    st.error("You do not have access to this page.")
    st.stop()

st.title("User Management")
users = list_users()
st.dataframe([{"Name": u.name, "Email": u.email, "Role": u.role, "Active": u.is_active}
              for u in users], hide_index=True, width="stretch")

add, edit = st.tabs(["Add user", "Edit user"])
with add, st.form("add", clear_on_submit=True):
    name = st.text_input("Name")
    email = st.text_input("Email")
    role = st.selectbox("Role", ROLES, index=2)
    password = st.text_input("Temporary password", type="password")
    if st.form_submit_button("Add user", type="primary"):
        try:
            create_user(me.id, name, email, password, role)
            st.rerun()
        except UserError as e:
            st.error(str(e))
with edit:
    by_email = {u.email: u for u in users}
    target = by_email[st.selectbox("User", list(by_email))]
    with st.form(f"edit{target.id}"):
        role = st.selectbox("Role", ROLES, index=ROLES.index(target.role))
        active = st.checkbox("Active", value=target.is_active)
        password = st.text_input("New password (leave blank to keep)", type="password")
        if st.form_submit_button("Save changes"):
            try:
                update_user(me.id, target.id, role, active, password)
                st.rerun()
            except UserError as e:
                st.error(str(e))

st.subheader("Backup")
st.caption("One zip with all data and uploaded files. It contains buyer data and password hashes: "
           "keep it on a company computer only.")
st.download_button("Download full backup", lambda: backup.create_backup(me.id),
                   file_name=f"fabric-backup-{date.today():%Y-%m-%d}.zip", mime="application/zip")
````

## pages/approvals.py

````python
import streamlit as st

from components import approval_views
from services import approvals

user = st.session_state.user
st.title("Approvals")
if message := st.session_state.pop("approval_flash", None):
    st.success(message)


def rerun(message):
    st.session_state.approval_flash = message
    st.rerun()


rows = approvals.list_submissions()
if not rows:
    st.info("No submissions yet. Record one from a fabric's Buyer approval tab.")
    st.stop()
buyers = st.multiselect("Buyer", sorted({r["Buyer"] for r in rows}))
if buyers:
    rows = [r for r in rows if r["Buyer"] in buyers]
k = approvals.summary(rows)
a, b, c, d = st.columns(4)
a.metric("Pending", k["pending"])
b.metric("Approval rate", "-" if k["approval_pct"] is None else f"{k['approval_pct']}%",
         help=f"{k['approved']} approved of {k['decided']} decided")
c.metric("Average days to decision", "-" if k["avg_days"] is None else k["avg_days"])
d.metric("Oldest pending (days)", "-" if k["oldest_pending"] is None else k["oldest_pending"])
status = st.segmented_control("Status", ["Pending", "Approved", "Rejected", "Resubmit", "All"],
                              default="Pending") or "All"
shown = [r for r in rows if status in ("All", r["Status"])]
if not shown:
    st.info("Nothing with this status.")
    st.stop()
if status == "Pending":
    shown.sort(key=lambda r: -r["Days"])
approval_views.table(shown)
approval_views.decision_panel(user, shown, rerun, "page")
````

## pages/dashboard.py

````python
from datetime import date

import pandas as pd
import streamlit as st

from auth.permissions import can
from services import reports
from services.fabrics import library_rows

user = st.session_state.user
st.title("Dashboard")
everything = library_rows()
if not everything:
    st.info("No fabrics yet.")
    st.stop()

a, b, c = st.columns(3)
date_from = a.date_input("Developed from", value=None, format="DD/MM/YYYY")
date_to = b.date_input("Developed to", value=None, format="DD/MM/YYYY")
buyers = c.multiselect("Buyer", sorted({r["Buyer"] for r in everything}))
if date_from and date_to and date_from > date_to:
    st.error("'Developed from' is after 'Developed to'.")
    st.stop()
data = reports.build(date_from, date_to, buyers)
if not data["fabrics"]:
    st.info("No fabrics match this filter.")
    st.stop()

figures = reports.kpis(data)
for start in (0, 4):
    for column, (label, value) in zip(st.columns(4), figures[start:start + 4]):
        column.metric(label, value)
st.caption(f"{figures[8][1]} failed test(s). Approval rate and days count decided submissions only.")

left, right = st.columns(2)
with left:
    st.subheader("Buyer-wise development")
    st.bar_chart(pd.DataFrame(data["buyers"]).set_index("Buyer")["Fabrics"])
with right:
    st.subheader("Monthly development")
    st.bar_chart(pd.DataFrame(data["monthly"]).set_index("Month")["Fabrics"])
left, right = st.columns(2)
with left:
    st.subheader("Approval status of fabrics")
    st.dataframe(data["status"], hide_index=True, width="stretch")
with right:
    st.subheader("Fabric types")
    st.dataframe(data["types"], hide_index=True, width="stretch")
st.subheader("Buyer performance")
st.dataframe(data["buyers"], hide_index=True, width="stretch")
if data["pending"]:
    st.subheader("Pending submissions, oldest first")
    st.dataframe([{k: p[k] for k in ("Fabric ID", "Buyer", "Sample", "Submitted", "Days")}
                  for p in data["pending"][:10]], hide_index=True, width="stretch")
if data["failed"]:
    st.subheader("Failed tests")
    st.dataframe([{k: t[k] for k in ("Fabric ID", "Rev", "Test", "Result", "Unit", "Min", "Max")}
                  for t in data["failed"]], hide_index=True, width="stretch")

if can(user.role, "export"):
    st.subheader("Export")
    period = (f"Developed {date_from:%d/%m/%Y}" if date_from else "Developed from start") + (
        f" to {date_to:%d/%m/%Y}" if date_to else " to today")
    period += f" · Buyers: {', '.join(buyers) if buyers else 'All'}"
    name = f"fabric-report-{date.today():%Y-%m-%d}"
    a, b = st.columns(2)
    a.download_button("Download Excel report", lambda: reports.excel_report(user.id, data, period),
                      file_name=f"{name}.xlsx", width="stretch",
                      mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet")
    b.download_button("Download PDF summary", lambda: reports.pdf_report(user.id, data, period),
                      file_name=f"{name}.pdf", mime="application/pdf", width="stretch")
````

## pages/import_export.py

````python
import streamlit as st

from auth.permissions import can
from services import excel_io
from services.fabrics import FabricError

user = st.session_state.user
if not can(user.role, "import"):
    st.error("You do not have access to this page.")
    st.stop()

st.title("Excel Import")
st.write("1. Download the template. 2. Copy your data into it. 3. Upload, check, then import.")
st.download_button("Download Excel template", excel_io.template(), "fabric-import-template.xlsx",
                   mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet")
if message := st.session_state.pop("import_flash", None):
    st.success(message)
upload = st.file_uploader("Filled template (.xlsx)", type=["xlsx"],
                          key=f"import{st.session_state.get('import_round', 0)}")
if upload:
    try:
        ready, problems = excel_io.check_file(upload.getvalue())
        st.write(f"**{len(ready)}** row(s) ready, **{len(problems)}** with problems.")
        if problems:
            st.error("Nothing will be imported until every row is correct.")
            st.text("\n".join(problems[:100]))
        elif ready:
            st.dataframe([{"Row": n, "Buyer": b, "Fabric Name": c["fabric_name"],
                           "Construction": c["construction"], "GSM": c["gsm"],
                           "Development Date": c["rev_date"]} for n, b, c, _ in ready],
                         hide_index=True, width="stretch")
            if st.button(f"Import {len(ready)} fabric(s)", type="primary"):
                codes = excel_io.import_file(user.id, upload.getvalue())
                st.session_state.import_flash = (
                    f"Imported {len(codes)} fabric(s): {codes[0]} to {codes[-1]}.")
                st.session_state.import_round = st.session_state.get("import_round", 0) + 1
                st.rerun()
        else:
            st.info("The file has no data rows.")
    except FabricError as e:
        st.error(str(e))
````

## pages/library.py

````python
from datetime import date

import pandas as pd
import streamlit as st

from auth.permissions import can
from components import approval_views, revision_views, test_views
from services import fabrics, reports, revisions
from services.fabrics import FabricError
from storage import files
from validators.fabric import COUNT_SYSTEMS, FABRIC_TYPES

user = st.session_state.user
NEW_BUYER = "+ New buyer"
YARN_KEYS = ["yarn_count", "count_system", "fibre", "percentage", "stitch_length"]


def go(view, fabric_id=None, message=None):
    st.session_state.library = (view, fabric_id)
    st.session_state.flash = message
    st.rerun()


def fabric_form(current=None):
    """Add when current is None, otherwise edit."""
    c = current or {}
    st.title(f"Edit {c['fabric_code']}" if current else "Add fabric")
    if not current:
        st.caption("Fabric ID is created automatically on save. Fields marked * are required.")
    buyers = fabrics.buyer_names()
    if c.get("buyer") and c["buyer"] not in buyers:
        buyers.append(c["buyer"])
    options = buyers + [NEW_BUYER]

    def number(column, label, key, step, fmt=None):
        value = c.get(key)
        if value is not None:
            value = int(value) if isinstance(step, int) else float(value)
        return column.number_input(label, value=value, step=step, format=fmt)

    with st.form(f"fabric{c.get('id', 'new')}"):
        a, b, d = st.columns(3)
        buyer = a.selectbox("Buyer Name *", options, placeholder="Select buyer",
                            index=options.index(c["buyer"]) if current else None)
        new_buyer = a.text_input(f"New buyer name (only if '{NEW_BUYER}' is selected)")
        holder = b.text_input("Buyer Holder *", c.get("buyer_holder", ""))
        dev_date = b.date_input("Development Date *", c.get("rev_date", date.today()),
                                max_value=date.today(), format="DD/MM/YYYY")
        if c.get("rev_no"):
            b.caption(f"This is the date of Revision {c['rev_no']}.")
        name = d.text_input("Fabric Name *", c.get("fabric_name", ""))
        ftype = d.selectbox("Fabric Type *", FABRIC_TYPES, placeholder="Select type",
                            index=FABRIC_TYPES.index(c["fabric_type"]) if current else None)
        a, b = st.columns(2)
        construction = a.text_input("Construction *", c.get("construction", ""),
                                    placeholder="e.g. Single Jersey")
        composition = b.text_input("Composition *", c.get("composition", ""),
                                   placeholder="e.g. 95% Cotton 5% Elastane")
        n = st.columns(5)
        gsm = number(n[0], "GSM (g/m²) *", "gsm", 1)
        width = number(n[1], "Finished Width (inch) *", "finished_width", 0.5, "%.2f")
        gauge = number(n[2], "Machine Gauge", "machine_gauge", 1)
        dia = number(n[3], "Machine Dia (inch)", "machine_dia", 1)
        sl = number(n[4], "Stitch Length (mm)", "stitch_length", 0.05, "%.2f")
        st.markdown("**Yarn details \\*** (percentages must total 100)")
        frame = pd.DataFrame(c.get("yarns") or [{"count_system": "Ne"}], columns=YARN_KEYS)
        for key in ("percentage", "stitch_length"):
            frame[key] = pd.to_numeric(frame[key]).astype(float)
        for key in ("yarn_count", "fibre"):
            frame[key] = frame[key].fillna("")
        yarns = st.data_editor(
            frame, num_rows="dynamic", hide_index=True, width="stretch",
            column_config={
                "yarn_count": st.column_config.TextColumn("Yarn Count", help="e.g. 30/1"),
                "count_system": st.column_config.SelectboxColumn(
                    "Count System", options=list(COUNT_SYSTEMS), default="Ne"),
                "fibre": st.column_config.TextColumn("Fibre"),
                "percentage": st.column_config.NumberColumn("%", min_value=0.0, max_value=100.0),
                "stitch_length": st.column_config.NumberColumn("Yarn SL (mm)", format="%.2f")})
        swatch = st.file_uploader("Fabric swatch image (JPG or PNG, up to 5 MB)",
                                  type=["jpg", "jpeg", "png"])
        save, cancel = st.columns([1, 6])
        saved = save.form_submit_button("Save", type="primary")
        cancelled = cancel.form_submit_button("Cancel")
    if cancelled:
        go("detail" if current else "list", c.get("id"))
    if saved:
        data = {"buyer": new_buyer if buyer == NEW_BUYER else buyer, "buyer_holder": holder,
                "fabric_name": name, "fabric_type": ftype, "construction": construction,
                "composition": composition, "gsm": gsm, "finished_width": width,
                "machine_gauge": gauge, "machine_dia": dia, "stitch_length": sl,
                "rev_date": dev_date}
        rows = yarns.to_dict("records")
        image = swatch.getvalue() if swatch else None
        try:
            if current:
                fabrics.update_fabric(user.id, c["id"], data, rows, image, c["rev_no"])
                go("detail", c["id"], "Changes saved.")
            else:
                new_id = fabrics.create_fabric(user.id, data, rows, image)
                go("detail", new_id, "Fabric saved.")
        except FabricError as e:
            st.error(str(e))


def show_swatch(key):
    image = files.load(key) if key else None
    if image:
        st.image(image, width="stretch")
    else:
        st.info("No swatch image")


def detail(fabric):
    allowed = fabrics.permissions(user, fabric)
    if st.button("← Back to library"):
        go("list")
    st.title(f"{fabric['fabric_code']} · {fabric['fabric_name']}")
    state = "Deleted" if fabric["is_deleted"] else "Locked" if fabric["is_locked"] else "Draft"
    st.caption(f"Revision {fabric['rev_no']} · {state} · Developed by {fabric['developer']}")
    left, right = st.columns([1, 2])
    with left:
        show_swatch(fabric["swatch"])
    with right:
        show = {"Buyer Name": fabric["buyer"], "Buyer Holder": fabric["buyer_holder"],
                "Fabric Type": fabric["fabric_type"], "Construction": fabric["construction"],
                "Composition": fabric["composition"], "GSM": fabric["gsm"],
                "Finished Width (inch)": fabric["finished_width"],
                "Machine Gauge": fabric["machine_gauge"], "Machine Dia (inch)": fabric["machine_dia"],
                "Stitch Length (mm)": fabric["stitch_length"],
                ("Revision Date" if fabric["rev_no"] else "Development Date"): fabric["rev_date"].strftime("%d/%m/%Y")}
        st.table(pd.DataFrame({"Parameter": show.keys(),
                               "Value": ["Not entered" if v is None else str(v) for v in show.values()]})
                 .set_index("Parameter"))
    if fabric["is_locked"]:
        st.info("This revision is locked. To change it, create a new revision in Revision history.")
    if not fabric["is_deleted"] and can(user.role, "export"):
        st.download_button("Download specification sheet (PDF)",
                           lambda: reports.fabric_sheet(user.id, fabric["id"]),
                           file_name=f"{fabric['fabric_code']}.pdf", mime="application/pdf")
    if not fabric["is_deleted"] and st.button("Find similar fabrics"):
        st.session_state.similar_to = fabric["id"]
        st.switch_page("pages/search.py")
    if allowed["edit"] and st.button("Edit", type="primary"):
        go("edit", fabric["id"])
    try:
        if allowed["delete"]:
            with st.popover("Delete"):
                st.write(f"Delete {fabric['fabric_code']}? An Admin can restore it.")
                if st.button("Yes, delete", key="confirm_delete"):
                    fabrics.set_deleted(user.id, fabric["id"], True)
                    go("list", message=f"{fabric['fabric_code']} deleted.")
        if allowed["restore"] and st.button("Restore", type="primary"):
            fabrics.set_deleted(user.id, fabric["id"], False)
            go("detail", fabric["id"], "Record restored.")
    except FabricError as e:
        st.error(str(e))
    st.divider()
    history = revisions.list_revisions(fabric["id"])
    spec_tab, history_tab, compare_tab, approval_tab, testing_tab = st.tabs(
        ["Technical specification", "Revision history", "Compare revisions", "Buyer approval",
         "Testing"])

    def rerun(message):
        go("detail", fabric["id"], message)

    with spec_tab:
        revision_views.specification(user, fabric, history[-1], allowed["edit"], rerun)
    with history_tab:
        if fabric["is_deleted"]:
            st.info("Restore the record to add revisions.")
        else:
            revision_views.history(user, fabric, history, rerun)
    with compare_tab:
        revision_views.comparison(fabric, history)
    with approval_tab:
        approval_views.fabric_tab(user, fabric, history, rerun)
    with testing_tab:
        test_views.fabric_tab(user, fabric, history, rerun)


def listing():
    title, add = st.columns([5, 1], vertical_alignment="bottom")
    title.title("Fabric Library")
    if add.button("+ Add fabric", type="primary", width="stretch"):
        go("add")
    show_deleted = user.role == "Admin" and st.toggle("Show deleted records")
    data = pd.DataFrame(fabrics.library_rows(deleted=show_deleted))
    if data.empty:
        st.info("No deleted records." if show_deleted else "No fabrics yet. Click Add fabric.")
        return
    text = st.text_input("Search Fabric ID, name, buyer, construction, composition or count").strip()
    a, b, c, d = st.columns(4)
    picks = {"Buyer": a.multiselect("Buyer", sorted(data["Buyer"].unique())),
             "Type": b.multiselect("Fabric Type", sorted(data["Type"].unique())),
             "Construction": c.multiselect("Construction", sorted(data["Construction"].unique()))}
    low, high = int(data["GSM"].min()), int(data["GSM"].max())
    if low < high:
        gsm = d.slider("GSM range", low, high, (low, high))
        data = data[data["GSM"].between(*gsm)]
    for column, chosen in picks.items():
        if chosen:
            data = data[data[column].isin(chosen)]
    if text:
        columns = ["Fabric ID", "Fabric Name", "Buyer", "Construction", "Composition", "Yarn Count"]
        data = data[data[columns].apply(
            lambda col: col.str.contains(text, case=False, regex=False)).any(axis=1)]
    st.caption(f"{len(data)} fabric(s)")
    if data.empty:
        return
    table, gallery = st.tabs(["Table", "Gallery"])
    with table:
        picked = st.dataframe(data.drop(columns="id"), hide_index=True, width="stretch",
                              on_select="rerun", selection_mode="single-row", key="grid")
        rows = picked.selection.rows
        labels = dict(zip(data["id"], data["Fabric ID"] + " · " + data["Fabric Name"]))
        a, b = st.columns([4, 1], vertical_alignment="bottom")
        chosen = a.selectbox("Open a fabric", list(labels), format_func=labels.get,
                             index=rows[0] if rows and rows[0] < len(labels) else 0)
        if b.button("Open", width="stretch"):
            go("detail", int(chosen))
    with gallery:
        page = 1
        if len(data) > 12:
            page = st.number_input("Page", 1, (len(data) - 1) // 12 + 1)
        columns = st.columns(4)
        for i, row in enumerate(data.iloc[(page - 1) * 12: page * 12].to_dict("records")):
            with columns[i % 4].container(border=True):
                show_swatch(fabrics.get_fabric(row["id"])["swatch"])
                st.markdown(f"**{row['Fabric ID']}**")
                st.caption(f"{row['Construction']} · {row['GSM']} GSM · {row['Buyer']}")
                if st.button("Open", key=f"open{row['id']}"):
                    go("detail", row["id"])


view, fabric_id = st.session_state.get("library", ("list", None))
if st.session_state.get("flash"):
    st.success(st.session_state.pop("flash"))
fabric = fabrics.get_fabric(fabric_id) if fabric_id else None
if fabric and fabric["is_deleted"] and user.role != "Admin":
    fabric = None
if view == "add":
    fabric_form()
elif view == "edit" and fabric and fabrics.permissions(user, fabric)["edit"]:
    fabric_form(fabric)
elif view == "detail" and fabric:
    detail(fabric)
else:
    listing()
````

## pages/search.py

````python
import pandas as pd
import streamlit as st

from services import search
from services.fabrics import library_rows
from validators.fabric import FABRIC_TYPES

st.title("Smart Search")
rows = library_rows()
if not rows:
    st.info("No fabrics yet.")
    st.stop()
st.caption("Searches the latest revision of each fabric. Deleted records are not included.")


def results(found, extra=(), key="r"):
    st.markdown(f"**{len(found)} fabric(s) found**")
    if not found:
        return
    columns = ["Fabric ID", *extra, "Buyer", "Fabric Name", "Type", "Construction", "Composition",
               "Yarn Count", "Gauge", "GSM", "Approval"]
    st.dataframe(pd.DataFrame(found)[columns], hide_index=True, width="stretch")
    labels = {r["id"]: f"{r['Fabric ID']} · {r['Fabric Name']}" for r in found}
    a, b = st.columns([4, 1], vertical_alignment="bottom")
    chosen = a.selectbox("Open a fabric", list(labels), format_func=labels.get, key=f"open{key}")
    if b.button("Open", width="stretch", key=f"go{key}"):
        st.session_state.library = ("detail", chosen)
        st.switch_page("pages/library.py")


by_id = {r["id"]: r for r in rows}
constructions = sorted({r["Construction"] for r in rows})
reference = st.session_state.pop("similar_to", None)
if reference in by_id:
    st.session_state.search_mode = "Similar fabric"
    st.session_state.reference = reference
mode = st.segmented_control("Search type", ["Criteria", "Similar fabric"], key="search_mode",
                            default=None if "search_mode" in st.session_state else "Criteria")

if mode != "Similar fabric":
    a, b, c = st.columns(3)
    fabric_id = a.text_input("Fabric ID")
    buyers = b.multiselect("Buyer", sorted({r["Buyer"] for r in rows}))
    types = c.multiselect("Fabric Type", FABRIC_TYPES)
    a, b, c = st.columns(3)
    cons = a.multiselect("Construction", constructions)
    composition = b.text_input("Composition", placeholder="e.g. cotton elastane")
    count = c.text_input("Yarn Count", placeholder="e.g. 30/1")
    a, b, c = st.columns(3)
    low = a.number_input("GSM from", value=None, min_value=0, step=5)
    high = b.number_input("GSM to", value=None, min_value=0, step=5)
    approved = c.checkbox("Approved fabrics only", help="Latest buyer decision is Approved")
    if low is not None and high is not None and low > high:
        st.error("'GSM from' is higher than 'GSM to'.")
    else:
        results(search.search(rows, fabric_id, buyers, types, cons, composition, count.strip(),
                              low, high, approved), key="c")
else:
    source = st.radio("Match against", ["An existing fabric", "A new buyer requirement"],
                      horizontal=True)
    if source == "An existing fabric":
        chosen = st.selectbox("Reference fabric", list(by_id), key="reference", format_func=lambda i:
                              f"{by_id[i]['Fabric ID']} · {by_id[i]['Fabric Name']}")
        target = by_id[chosen]
        st.caption(f"{target['Type']} · {target['Construction']} · {target['Composition']} · "
                   f"{target['Yarn Count']} · Gauge {target['Gauge'] or 'not entered'} · "
                   f"{target['GSM']} GSM")
    else:
        a, b, c = st.columns(3)
        target = {"Type": a.selectbox("Fabric Type", FABRIC_TYPES, index=None, placeholder="Any"),
                  "Construction": b.selectbox("Construction", constructions, index=None,
                                              placeholder="Any"),
                  "Composition": c.text_input("Composition", placeholder="e.g. 100% Cotton")}
        a, b, c = st.columns(3)
        target["Yarn Count"] = a.selectbox(
            "Yarn Count", sorted({r["Yarn Count"] for r in rows}), index=None, placeholder="Any")
        target["Gauge"] = b.number_input("Machine Gauge", value=None, min_value=1, step=1)
        target["GSM"] = c.number_input("GSM", value=None, min_value=1, step=5)
    a, b = st.columns(2)
    tolerance = a.slider("GSM tolerance (±%)", 0, 20, 5)
    _, total = search.similar([], target)
    if not total:
        st.info("Enter at least one requirement.")
    else:
        minimum = 1
        if total > 1:
            minimum = b.slider("Minimum matching parameters", 1, total, (total + 1) // 2,
                               key=f"min{total}")
        found, _ = search.similar(rows, target, tolerance, minimum)
        results(found, ["Score", "Matched", "GSM diff"], key="s")
        st.caption("Score counts matching parameters with equal weight. It is a shortlist aid; "
                   "confirm suitability on the physical swatch and test results.")
````

## pages/testing.py

````python
import streamlit as st

from components import test_views
from services import testing

user = st.session_state.user
st.title("Testing")
if message := st.session_state.pop("testing_flash", None):
    st.success(message)


def rerun(message):
    st.session_state.testing_flash = message
    st.rerun()


rows = testing.list_tests()
if not rows:
    st.info("No test records yet. Add one from a fabric's Testing tab.")
    st.stop()
a, b, c = st.columns(3)
for column, label, holder in (("Buyer", "Buyer", a), ("Test", "Test", b), ("Verdict", "Verdict", c)):
    chosen = holder.multiselect(label, sorted({r[column] for r in rows}))
    if chosen:
        rows = [r for r in rows if r[column] in chosen]
if not rows:
    st.info("No records match.")
    st.stop()
st.caption(f"{len(rows)} record(s), {sum(r['Verdict'] == 'Fail' for r in rows)} failed")
test_views.table(rows)
test_views.record_actions(user, rows, rerun, "page")
````

## render.yaml

````yaml
# Render Blueprint. Paid plans: the free ones lose uploads and expire the database.
databases:
  - name: fabric-db
    plan: 0.1c-256mb
    diskSizeGB: 1
    region: singapore
    ipAllowList: []        # reachable only from the app
services:
  - type: web
    name: interstoff-fabric-library
    runtime: python
    plan: 0.5c-512mb
    region: singapore
    buildCommand: pip install -r requirements.txt
    preDeployCommand: python -m alembic upgrade head
    startCommand: streamlit run app.py --server.port $PORT --server.address 0.0.0.0 --server.headless true
    healthCheckPath: /_stcore/health
    disk:
      name: fabric-files
      mountPath: /var/data
      sizeGB: 5
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: fabric-db
          property: connectionString
      - key: STORAGE_DIR
        value: /var/data/files
````

## requirements-dev.txt

````text
-r requirements.txt
pytest==9.1.1
pypdf==6.17.0
````

## requirements.txt

````text
streamlit==1.68.0
sqlalchemy==2.1.10
alembic==1.20.1
psycopg[binary]==3.3.10
bcrypt==5.1.0
python-dotenv==1.2.3
pillow==12.3.0
openpyxl==3.1.5
reportlab==5.0.1
````

## scripts/__init__.py

(empty file)

## scripts/backup.py

````python
"""python -m scripts.backup [folder]"""
import sys
from datetime import datetime
from pathlib import Path

from services.backup import create_backup

folder = Path(sys.argv[1] if len(sys.argv) > 1 else ".")
folder.mkdir(parents=True, exist_ok=True)
path = folder / f"fabric-backup-{datetime.now():%Y-%m-%d-%H%M}.zip"
path.write_bytes(create_backup())
print(f"Backup written: {path}")
````

## scripts/create_admin.py

````python
"""Create the first Admin account:  python -m scripts.create_admin"""
from getpass import getpass

from sqlalchemy import select

from auth.security import hash_password
from db.base import session_scope
from db.models import User


def main():
    name = input("Admin name: ").strip()
    email = input("Admin email: ").strip().lower()
    password = getpass("Password (8+ characters, hidden while typing): ")
    if not name or "@" not in email:
        raise SystemExit("Name and a valid email are required.")
    try:
        hashed = hash_password(password)
    except ValueError as e:
        raise SystemExit(str(e))
    with session_scope() as s:
        if s.scalar(select(User.id).where(User.email == email)):
            raise SystemExit("This email is already registered.")
        s.add(User(name=name, email=email, password_hash=hashed, role="Admin"))
    print("Admin created.")


if __name__ == "__main__":
    main()
````

## scripts/restore.py

````python
"""python -m scripts.restore backup.zip   (into an empty, migrated database)"""
import sys
from pathlib import Path

from services.backup import BackupError, restore_backup

if len(sys.argv) != 2:
    raise SystemExit("Usage: python -m scripts.restore backup.zip")
try:
    manifest = restore_backup(Path(sys.argv[1]).read_bytes())
except BackupError as e:
    raise SystemExit(str(e))
print(f"Restored backup of {manifest['created']}: {manifest['rows']}")
if manifest["missing_files"]:
    print(f"Warning: {len(manifest['missing_files'])} file(s) were missing when it was taken.")
````

## services/__init__.py

(empty file)

## services/approvals.py

````python
"""Module D: buyer submission and approval."""
from datetime import date

from sqlalchemy import select

from auth.permissions import ENGINEER, can
from db.base import session_scope
from db.models import Buyer, Fabric, FabricRevision, Submission
from services.fabrics import FabricError, _actor

SAMPLE_TYPES = ("Lab sample", "Lab dip", "Strike-off", "Handloom", "Fit sample fabric",
                "Bulk approval sample", "Other")
DECISIONS = ("Approved", "Rejected", "Resubmit")


def list_submissions(fabric_id: int | None = None, include_removed: bool = False) -> list[dict]:
    query = (select(Submission, FabricRevision.rev_no, Fabric, Buyer.name)
             .join(FabricRevision, FabricRevision.id == Submission.revision_id)
             .join(Fabric, Fabric.id == FabricRevision.fabric_id)
             .join(Buyer, Buyer.id == Fabric.buyer_id)
             .where(~Fabric.is_deleted).order_by(Submission.submitted_on, Submission.id))
    if fabric_id:
        query = query.where(Fabric.id == fabric_id)
    if not include_removed:
        query = query.where(~Submission.is_deleted)
    with session_scope() as s:
        return [{"id": x.id, "fabric_id": f.id, "Fabric ID": f.fabric_code, "Buyer": buyer,
                 "Fabric Name": f.fabric_name, "Rev": rev, "Sample": x.sample_type,
                 "Submitted": x.submitted_on, "Status": x.status, "Decided": x.decided_on,
                 "Days": ((x.decided_on or date.today()) - x.submitted_on).days,
                 "Comment": x.buyer_comment or "", "removed": x.is_deleted}
                for x, rev, f, buyer in s.execute(query)]


def summary(rows: list[dict]) -> dict:
    """Approval % is of decided submissions only. Lead time = submitted to decision."""
    decided = [r for r in rows if r["Status"] != "Pending"]
    pending = [r for r in rows if r["Status"] == "Pending"]
    approved = sum(r["Status"] == "Approved" for r in decided)
    return {"total": len(rows), "pending": len(pending), "approved": approved,
            "decided": len(decided),
            "approval_pct": round(approved / len(decided) * 100, 1) if decided else None,
            "avg_days": round(sum(r["Days"] for r in decided) / len(decided), 1) if decided else None,
            "oldest_pending": max((r["Days"] for r in pending), default=None)}


def submit(actor_id: int, fabric_id: int, rev_no: int, sample_type: str,
           submitted_on: date) -> None:
    """Records a submission and locks that revision."""
    if sample_type not in SAMPLE_TYPES:
        raise FabricError("Select a sample type.")
    with session_scope(actor_id) as s:
        user = _actor(s, actor_id)
        fabric = s.get(Fabric, fabric_id, with_for_update=True)
        if not fabric or fabric.is_deleted:
            raise FabricError("This fabric no longer exists.")
        rev = next((r for r in fabric.revisions if r.rev_no == rev_no), None)
        if not rev:
            raise FabricError("Revision not found.")
        if user.role == ENGINEER and rev.developer_id != user.id:
            raise FabricError("You can submit only your own revision. Ask your Manager.")
        if not submitted_on or not rev.rev_date <= submitted_on <= date.today():
            raise FabricError("Submission date must be between the revision date and today.")
        if s.scalar(select(Submission.id).where(
                Submission.revision_id == rev.id, Submission.sample_type == sample_type,
                Submission.status == "Pending", ~Submission.is_deleted)):
            raise FabricError("This sample type is already pending for this revision.")
        s.add(Submission(revision_id=rev.id, sample_type=sample_type, submitted_on=submitted_on))
        if not rev.is_locked:
            rev.is_locked = True


def _submission(s, actor_id: int, submission_id: int) -> tuple:
    user = _actor(s, actor_id)
    if not can(user.role, "update_status"):
        raise FabricError("Only a Manager or Admin can update approval status.")
    row = s.get(Submission, submission_id, with_for_update=True)
    if not row or row.is_deleted:
        raise FabricError("Submission not found.")
    return user, row


def decide(actor_id: int, submission_id: int, status: str, decided_on: date,
           comment: str = "") -> None:
    if status not in DECISIONS:
        raise FabricError("Select Approved, Rejected or Resubmit.")
    comment = (comment or "").strip()
    if status != "Approved" and not comment:
        raise FabricError("Enter the buyer's comment for Rejected or Resubmit.")
    with session_scope(actor_id) as s:
        _, row = _submission(s, actor_id, submission_id)
        if row.status != "Pending":
            raise FabricError("This submission already has a decision.")
        if not decided_on or not row.submitted_on <= decided_on <= date.today():
            raise FabricError("Decision date must be between the submission date and today.")
        row.status, row.decided_on, row.buyer_comment = status, decided_on, comment or None


def reopen(actor_id: int, submission_id: int) -> None:
    """Admin correction for a decision entered by mistake."""
    with session_scope(actor_id) as s:
        user, row = _submission(s, actor_id, submission_id)
        if user.role != "Admin":
            raise FabricError("Only an Admin can reopen a decision.")
        row.status, row.decided_on = "Pending", None


def remove(actor_id: int, submission_id: int) -> None:
    """Hides a pending entry made by mistake. The revision stays locked."""
    with session_scope(actor_id) as s:
        _, row = _submission(s, actor_id, submission_id)
        if row.status != "Pending":
            raise FabricError("Only a pending submission can be removed.")
        row.is_deleted = True
````

## services/backup.py

````python
"""Full backup (all tables + uploaded files) in one zip, and restore into an empty database."""
import io
import json
import zipfile
from datetime import date, datetime
from decimal import Decimal
from pathlib import Path

from sqlalchemy import Date, DateTime, Numeric, func, insert, select, text

import db.models  # noqa: F401
from auth.permissions import can
from config.settings import storage_dir
from db.base import Base, session_scope
from db.models import Attachment, BackupLog, User
from storage import files


class BackupError(ValueError):
    pass


def _plain(value):
    if isinstance(value, (date, datetime)):
        return value.isoformat()
    return str(value) if isinstance(value, Decimal) else value


def _typed(column, value):
    if value is None:
        return None
    if isinstance(column.type, DateTime):
        return datetime.fromisoformat(value)
    if isinstance(column.type, Date):
        return date.fromisoformat(value)
    if isinstance(column.type, Numeric):
        return Decimal(value)
    return value


def _version(s) -> str:
    return s.execute(text("SELECT version_num FROM alembic_version")).scalar_one()


def create_backup(actor_id: int | None = None) -> bytes:
    """actor_id is None only for the command line script run by the server owner."""
    out, missing = io.BytesIO(), []
    with session_scope() as s:
        # One consistent picture even if people are saving at the same time.
        s.connection(execution_options={"isolation_level": "REPEATABLE READ"})
        if actor_id is not None:
            user = s.get(User, actor_id)
            if not user or not user.is_active or not can(user.role, "manage_backups"):
                raise BackupError("Only an Admin can take a backup.")
        with zipfile.ZipFile(out, "w", zipfile.ZIP_DEFLATED) as z:
            counts = {}
            for table in Base.metadata.sorted_tables:
                rows = [{k: _plain(v) for k, v in row._mapping.items()}
                        for row in s.execute(select(table).order_by(table.c.id))]
                counts[table.name] = len(rows)
                z.writestr(f"data/{table.name}.json", json.dumps(rows, ensure_ascii=False))
            for key in s.scalars(select(Attachment.storage_key)):
                content = files.load(key)
                if content is None:
                    missing.append(key)
                else:
                    z.writestr(f"files/{key}", content)
            z.writestr("manifest.json", json.dumps(
                {"schema": _version(s), "created": datetime.now().isoformat(timespec="seconds"),
                 "rows": counts, "missing_files": missing}))
    with session_scope(actor_id) as s:
        s.add(BackupLog(result="missing files" if missing else "ok"))
    return out.getvalue()


def restore_backup(content: bytes) -> dict:
    """Refuses to touch a database that already has users or fabrics."""
    with zipfile.ZipFile(io.BytesIO(content)) as z, session_scope() as s:
        manifest = json.loads(z.read("manifest.json"))
        if manifest["schema"] != _version(s):
            raise BackupError(f"Backup is from database version {manifest['schema']}; this one is "
                              f"{_version(s)}. Use matching software, then upgrade.")
        tables = Base.metadata.sorted_tables
        for name in ("users", "buyers", "fabrics"):
            if s.scalar(select(func.count()).select_from(Base.metadata.tables[name])):
                raise BackupError("The database is not empty. Restore only into a new database.")
        # The lock triggers would refuse the yarn and wash rows of locked revisions.
        for table in ("fabric_yarns", "wash_results"):
            s.execute(text(f"ALTER TABLE {table} DISABLE TRIGGER USER"))
        for table in tables:
            rows = json.loads(z.read(f"data/{table.name}.json"))
            if rows:
                s.connection().execute(insert(table), [
                    {c.name: _typed(c, row[c.name]) for c in table.columns} for row in rows])
                s.execute(text(f"SELECT setval(pg_get_serial_sequence('{table.name}', 'id'), "
                               f"(SELECT max(id) FROM {table.name}))"))
        for table in ("fabric_yarns", "wash_results"):
            s.execute(text(f"ALTER TABLE {table} ENABLE TRIGGER USER"))
        folder = Path(storage_dir())
        folder.mkdir(parents=True, exist_ok=True)
        for name in z.namelist():
            if name.startswith("files/"):
                (folder / Path(name).name).write_bytes(z.read(name))
    return manifest
````

## services/excel_io.py

````python
"""Excel import of existing development data."""
import io
import zipfile
from datetime import date, datetime

from openpyxl import Workbook, load_workbook
from openpyxl.styles import Font, PatternFill
from openpyxl.utils import get_column_letter
from openpyxl.worksheet.datavalidation import DataValidation

from auth.permissions import can
from db.base import session_scope
from services.fabrics import FabricError, _actor, insert_fabric, library_rows
from services.search import composition_key, norm
from validators.fabric import COUNT_SYSTEMS, FABRIC_TYPES, validate

FIELDS = {"Buyer Name": "buyer", "Buyer Holder": "buyer_holder", "Fabric Name": "fabric_name",
          "Fabric Type": "fabric_type", "Construction": "construction", "Composition": "composition",
          "GSM": "gsm", "Finished Width (inch)": "finished_width", "Machine Gauge": "machine_gauge",
          "Machine Dia (inch)": "machine_dia", "Stitch Length (mm)": "stitch_length",
          "Development Date": "rev_date"}
YARNS = 4
YARN_HEADERS = [f"Yarn {i} {part}" for i in range(1, YARNS + 1)
                for part in ("Count", "System", "Fibre", "%")]
HEADERS = list(FIELDS) + YARN_HEADERS
NUMBERS = ("gsm", "finished_width", "machine_gauge", "machine_dia", "stitch_length")
MAX_ROWS, MAX_BYTES = 2000, 5 * 1024 * 1024


def template() -> bytes:
    book = Workbook()
    sheet = book.active
    sheet.title = "Fabrics"
    sheet.append(HEADERS)
    for i, cell in enumerate(sheet[1], 1):
        cell.font = Font(bold=True, color="FFFFFF")
        cell.fill = PatternFill("solid", fgColor="1F4E79")
        sheet.column_dimensions[get_column_letter(i)].width = max(len(cell.value) + 4, 14)
    sheet.freeze_panes = "A2"
    for header, options in [("Fabric Type", FABRIC_TYPES)] + [
            (f"Yarn {i} System", COUNT_SYSTEMS) for i in range(1, YARNS + 1)]:
        rule = DataValidation(type="list", formula1=f'"{",".join(options)}"', allow_blank=True)
        sheet.add_data_validation(rule)
        letter = get_column_letter(HEADERS.index(header) + 1)
        rule.add(f"{letter}2:{letter}{MAX_ROWS + 1}")
    for i in range(1, YARNS + 1):     # keeps 30/1 as text, not a date
        letter = get_column_letter(HEADERS.index(f"Yarn {i} Count") + 1)
        for row in range(2, 502):
            sheet[f"{letter}{row}"].number_format = "@"
    help_sheet = book.create_sheet("Instructions")
    for line in ["One row = one fabric. Start from row 2 of the Fabrics sheet. Do not rename columns.",
                 "Required: all columns up to Composition, GSM, Finished Width, Development Date, "
                 "and at least one yarn.",
                 "Development Date: DD/MM/YYYY. Fabric Type: Solid, AOP or YD.",
                 "Yarn percentages of a row must total 100. Count System: Ne or Denier.",
                 "Example yarn: Count 30/1, System Ne, Fibre Combed cotton, % 95"]:
        help_sheet.append([line])
    help_sheet.column_dimensions["A"].width = 110
    out = io.BytesIO()
    book.save(out)
    return out.getvalue()


def _date(value):
    if isinstance(value, datetime):
        return value.date()
    if isinstance(value, date) or value is None:
        return value
    for fmt in ("%d/%m/%Y", "%d-%m-%Y", "%d.%m.%Y", "%Y-%m-%d"):
        try:
            return datetime.strptime(str(value).strip(), fmt).date()
        except ValueError:
            pass
    raise ValueError(f"Development Date '{value}' is not DD/MM/YYYY.")


def _parse(cells: dict) -> tuple[dict, list[dict]]:
    """cells: header -> openpyxl cell."""
    value = lambda h: None if h not in cells or cells[h].value in (None, "") else cells[h].value
    data = {key: value(header) for header, key in FIELDS.items()}
    data["rev_date"] = _date(data["rev_date"])
    kind = str(data["fabric_type"] or "").strip().lower()
    data["fabric_type"] = next((t for t in FABRIC_TYPES if t.lower() == kind), None)
    for key in NUMBERS:
        if data[key] is not None:
            try:
                number = float(str(data[key]).replace(",", "").strip())
            except ValueError:
                raise ValueError(f"'{data[key]}' is not a number ({key.replace('_', ' ')}).") from None
            if key in ("gsm", "machine_gauge", "machine_dia"):
                if number != int(number):
                    raise ValueError(f"{key.replace('_', ' ')} must be a whole number.")
                number = int(number)
            data[key] = number
    yarns = []
    for i in range(1, YARNS + 1):
        count, system, fibre, share = (value(f"Yarn {i} {p}") for p in ("Count", "System", "Fibre", "%"))
        if count is None and fibre is None and share is None:
            continue
        if isinstance(count, (date, datetime)):
            raise ValueError(f"Yarn {i} Count was turned into a date by Excel. Type it as text.")
        if share is not None:
            percent_cell = "%" in cells[f"Yarn {i} %"].number_format
            try:
                share = float(str(share).replace("%", "").strip())
            except ValueError:
                raise ValueError(f"Yarn {i} % is not a number.") from None
            share = round(share * 100 if percent_cell else share, 2)
        system = next((c for c in COUNT_SYSTEMS if c.lower() == str(system or "").strip().lower()),
                      system)
        yarns.append({"yarn_count": None if count is None else str(count), "count_system": system,
                      "fibre": fibre, "percentage": share, "stitch_length": None})
    return data, yarns


def _signature(buyer, name, construction, composition, gsm, on):
    return (norm(buyer), norm(name), norm(construction), composition_key(composition), int(gsm), on)


def check_file(content: bytes) -> tuple[list[tuple], list[str]]:
    """Returns (rows ready to import, problems). Nothing is written."""
    if len(content) > MAX_BYTES:
        raise FabricError("File is larger than 5 MB.")
    try:
        with zipfile.ZipFile(io.BytesIO(content)) as z:
            if sum(i.file_size for i in z.infolist()) > 50 * 1024 * 1024:
                raise FabricError("File is too large when opened.")
        book = load_workbook(io.BytesIO(content), data_only=True)
    except FabricError:
        raise
    except Exception:
        raise FabricError("This is not a readable .xlsx file.") from None
    sheet = book["Fabrics"] if "Fabrics" in book.sheetnames else book.worksheets[0]
    headers = [str(c.value or "").strip() for c in sheet[1]]
    missing = [h for h in FIELDS if h not in headers] + [h for h in YARN_HEADERS[:4] if h not in headers]
    if missing:
        raise FabricError("Missing column(s): " + ", ".join(missing) + ". Use the template.")
    existing = {_signature(r["Buyer"], r["Fabric Name"], r["Construction"], r["Composition"],
                           r["GSM"], r["Dev. Date"]) for r in library_rows()}
    ready, problems, seen = [], [], set()
    for number, row in enumerate(sheet.iter_rows(min_row=2), 2):
        if all(c.value in (None, "") for c in row):
            continue
        if len(ready) + len(problems) >= MAX_ROWS:
            raise FabricError(f"More than {MAX_ROWS} rows. Split the file.")
        try:
            data, yarns = _parse(dict(zip(headers, row)))
            clean, yarn_rows, errors = validate(data, yarns)
            buyer = " ".join(str(data["buyer"] or "").split())
            if not buyer or len(buyer) > 100:
                errors.append("Buyer Name is required (maximum 100 characters).")
            if errors:
                raise ValueError(" ".join(errors))
            key = _signature(buyer, clean["fabric_name"], clean["construction"],
                             clean["composition"], clean["gsm"], clean["rev_date"])
            if key in existing or key in seen:
                raise ValueError("Duplicate of a fabric already in the library or earlier in the file.")
            seen.add(key)
            ready.append((number, buyer, clean, yarn_rows))
        except (ValueError, ArithmeticError) as e:
            problems.append(f"Row {number}: {e}")
    return ready, problems


def import_file(actor_id: int, content: bytes) -> list[str]:
    """All rows or none. Returns the new Fabric IDs."""
    with session_scope() as s:
        if not can(_actor(s, actor_id).role, "import"):
            raise FabricError("Only a Manager or Admin can import.")
    ready, problems = check_file(content)
    if problems:
        raise FabricError("Correct all rows first. Nothing was imported.")
    if not ready:
        raise FabricError("The file has no data rows.")
    with session_scope(actor_id) as s:
        return [insert_fabric(s, actor_id, buyer, clean, rows).fabric_code
                for _, buyer, clean, rows in ready]
````

## services/fabrics.py

````python
"""Fabric Master (Module A). Every write re-checks the user's role here, not only on screen."""
from sqlalchemy import delete, func, select
from sqlalchemy.orm import selectinload

from auth.permissions import ENGINEER, can, can_edit_revision
from db.base import session_scope
from db.models import Attachment, Buyer, Fabric, FabricRevision, FabricYarn, Submission, User
from storage import files
from validators.fabric import validate

HEADER = ("buyer_holder", "fabric_name", "fabric_type")
TECHNICAL = ("rev_date", "construction", "composition", "gsm", "finished_width",
             "machine_gauge", "machine_dia", "stitch_length")


class FabricError(ValueError):
    """A message that is safe to show on screen."""


def next_fabric_code(session, year: int) -> str:
    # Transaction-level lock: two users saving together cannot get the same ID.
    session.execute(select(func.pg_advisory_xact_lock(year)))
    prefix = f"FDL-{year}-"
    codes = session.scalars(select(Fabric.fabric_code).where(Fabric.fabric_code.like(prefix + "%")))
    last = max((int(c.removeprefix(prefix)) for c in codes), default=0)
    return f"{prefix}{last + 1:04d}"


def library_rows(deleted: bool = False) -> list[dict]:
    """One row per fabric, showing its latest revision."""
    query = (select(Fabric).where(Fabric.is_deleted == deleted).order_by(Fabric.fabric_code)
             .options(selectinload(Fabric.buyer),
                      selectinload(Fabric.revisions).selectinload(FabricRevision.yarns)))
    with session_scope() as s:
        status = {}
        for fabric_id, rev_no, value in s.execute(
                select(FabricRevision.fabric_id, FabricRevision.rev_no, Submission.status)
                .join(Submission, Submission.revision_id == FabricRevision.id)
                .where(~Submission.is_deleted)
                .order_by(Submission.submitted_on, Submission.id)):
            status[fabric_id] = f"{value} (Rev {rev_no})"   # newest submission wins
        rows = []
        for f in s.scalars(query):
            r = f.revisions[-1]
            rows.append({"id": f.id, "Fabric ID": f.fabric_code, "Buyer": f.buyer.name,
                         "Buyer Holder": f.buyer_holder, "Fabric Name": f.fabric_name,
                         "Type": f.fabric_type, "Construction": r.construction,
                         "Composition": r.composition,
                         "Yarn Count": " + ".join(f"{y.yarn_count} {y.count_system}" for y in r.yarns),
                         "Gauge": r.machine_gauge, "GSM": r.gsm,
                         "Width (in)": float(r.finished_width),
                         "SL (mm)": float(r.stitch_length) if r.stitch_length else None,
                         "Dev. Date": f.revisions[0].rev_date, "Rev": r.rev_no,
                         "Approval": status.get(f.id, "Not submitted")})
        return rows


def buyer_names() -> list[str]:
    with session_scope() as s:
        return list(s.scalars(select(Buyer.name).where(Buyer.is_active).order_by(Buyer.name)))


def get_fabric(fabric_id: int) -> dict | None:
    with session_scope() as s:
        f = s.get(Fabric, fabric_id)
        if not f:
            return None
        r = f.revisions[-1]
        swatch = s.scalar(select(Attachment.storage_key).join(
                              FabricRevision, FabricRevision.id == Attachment.revision_id)
                          .where(FabricRevision.fabric_id == f.id, Attachment.kind == "swatch")
                          .order_by(FabricRevision.rev_no.desc(), Attachment.id.desc()).limit(1))
        data = {k: getattr(f, k) for k in HEADER} | {k: getattr(r, k) for k in TECHNICAL}
        yarns = [{k: getattr(y, k) for k in
                  ("yarn_count", "count_system", "fibre", "percentage", "stitch_length")}
                 for y in sorted(r.yarns, key=lambda y: y.id)]
        return data | {"id": f.id, "fabric_code": f.fabric_code, "buyer": f.buyer.name,
                       "is_deleted": f.is_deleted, "rev_no": r.rev_no, "is_locked": r.is_locked,
                       "developer_id": r.developer_id, "developer": r.developer.name,
                       "all_draft": not any(x.is_locked for x in f.revisions),
                       "yarns": yarns, "swatch": swatch}


def permissions(user, fabric: dict) -> dict:
    """What this user may do with this fabric (the dict from get_fabric)."""
    live = not fabric["is_deleted"]
    edit = live and can_edit_revision(user.role, user.id, fabric["developer_id"], fabric["is_locked"])
    own_draft = fabric["developer_id"] == user.id and fabric["all_draft"]
    return {"edit": edit,
            "delete": live and (can(user.role, "delete_any") or own_draft),
            "restore": not live and can(user.role, "restore")}


def _actor(s, actor_id: int) -> User:
    user = s.get(User, actor_id)
    if not user or not user.is_active or not can(user.role, "add_records"):
        raise FabricError("Your account cannot change fabric records.")
    return user


def _buyer(s, name: str) -> Buyer:
    name = " ".join((name or "").split())
    if not name or len(name) > 100:
        raise FabricError("Buyer Name is required (maximum 100 characters).")
    s.execute(select(func.pg_advisory_xact_lock(1)))   # stops two users adding the same buyer
    buyer = s.scalar(select(Buyer).where(func.lower(Buyer.name) == name.lower()))
    if not buyer:
        buyer = Buyer(name=name)
        s.add(buyer)
        s.flush()
    return buyer


def _checked(data: dict, yarns: list[dict], swatch: bytes | None):
    clean, rows, errors = validate(data, yarns)
    image = None
    if swatch:
        try:
            image = files.clean_image(swatch)
        except ValueError as e:
            errors.append(str(e))
    if errors:
        raise FabricError("\n".join(f"- {e}" for e in errors))
    return clean, rows, image


def _add_swatch(s, revision_id: int, image: bytes, code: str) -> str:
    key = files.save(image)
    s.add(Attachment(revision_id=revision_id, kind="swatch", file_name=f"{code}.jpg",
                     storage_key=key))
    return key


def insert_fabric(s, actor_id: int, buyer_name: str, clean: dict, rows: list[dict]) -> Fabric:
    """Adds a validated fabric with Revision 0. Shared by the Add form and Excel import."""
    buyer = _buyer(s, buyer_name)
    code = next_fabric_code(s, clean["rev_date"].year)
    fabric = Fabric(fabric_code=code, buyer_id=buyer.id, **{k: clean[k] for k in HEADER})
    s.add(fabric)
    s.flush()
    revision = FabricRevision(fabric_id=fabric.id, rev_no=0, developer_id=actor_id,
                              change_note="Initial development",
                              **{k: clean[k] for k in TECHNICAL})
    s.add(revision)
    s.flush()
    s.add_all(FabricYarn(revision_id=revision.id, **row) for row in rows)
    fabric.revisions_new = revision.id
    return fabric


def create_fabric(actor_id: int, data: dict, yarns: list[dict], swatch: bytes | None = None) -> int:
    clean, rows, image = _checked(data, yarns, swatch)
    key = None
    try:
        with session_scope(actor_id) as s:
            _actor(s, actor_id)
            fabric = insert_fabric(s, actor_id, data.get("buyer"), clean, rows)
            if image:
                key = _add_swatch(s, fabric.revisions_new, image, fabric.fabric_code)
        return fabric.id
    except Exception:
        if key:
            files.remove(key)
        raise


def update_fabric(actor_id: int, fabric_id: int, data: dict, yarns: list[dict],
                  swatch: bytes | None = None, rev_no: int | None = None) -> None:
    """Edits the latest revision while it is still a draft."""
    clean, rows, image = _checked(data, yarns, swatch)
    key = None
    try:
        with session_scope(actor_id) as s:
            user = _actor(s, actor_id)
            fabric = s.get(Fabric, fabric_id, with_for_update=True)
            if not fabric or fabric.is_deleted:
                raise FabricError("This fabric no longer exists.")
            rev = fabric.revisions[-1]
            if rev_no is not None and rev.rev_no != rev_no:
                raise FabricError("Someone added a newer revision. Reload the fabric and try again.")
            if not can_edit_revision(user.role, user.id, rev.developer_id, rev.is_locked):
                raise FabricError("You cannot edit this record. It is locked or not your draft.")
            if len(fabric.revisions) > 1:
                if clean["rev_date"] < fabric.revisions[-2].rev_date:
                    raise FabricError("Revision date cannot be before the previous revision.")
                # Buyer and name are shared by every revision, so protect the history.
                changed = (any(getattr(fabric, k) != clean[k] for k in HEADER)
                           or fabric.buyer.name.lower() != " ".join(data["buyer"].split()).lower())
                if changed and user.role == ENGINEER:
                    raise FabricError("Buyer, holder, name and type can be changed only by a "
                                      "Manager or Admin once a fabric has revisions.")
            fabric.buyer_id = _buyer(s, data.get("buyer")).id
            for field in HEADER:
                setattr(fabric, field, clean[field])
            for field in TECHNICAL:
                setattr(rev, field, clean[field])
            old = sorted(rev.yarns, key=lambda y: y.id)
            if [{k: getattr(y, k) for k in rows[0]} for y in old] != rows:
                s.execute(delete(FabricYarn).where(FabricYarn.revision_id == rev.id))
                s.add_all(FabricYarn(revision_id=rev.id, **row) for row in rows)
            if image:
                key = _add_swatch(s, rev.id, image, fabric.fabric_code)
    except Exception:
        if key:
            files.remove(key)
        raise


def set_deleted(actor_id: int, fabric_id: int, deleted: bool) -> None:
    """Delete only hides the record. Nothing is removed from the database."""
    with session_scope(actor_id) as s:
        user = _actor(s, actor_id)
        fabric = s.get(Fabric, fabric_id, with_for_update=True)
        if not fabric:
            raise FabricError("This fabric no longer exists.")
        if deleted:
            own_draft = (fabric.revisions[-1].developer_id == user.id
                         and not any(r.is_locked for r in fabric.revisions))
            if not (can(user.role, "delete_any") or own_draft):
                raise FabricError("You can delete only your own draft records.")
        elif not can(user.role, "restore"):
            raise FabricError("Only an Admin can restore a record.")
        fabric.is_deleted = deleted
````

## services/reports.py

````python
"""Module H: dashboard figures and Excel / PDF export."""
import io
from datetime import date
from xml.sax.saxutils import escape

from openpyxl import Workbook
from openpyxl.styles import Alignment, Font, PatternFill
from openpyxl.utils import get_column_letter
from reportlab.lib import colors
from reportlab.lib.pagesizes import A4, landscape
from reportlab.lib.styles import getSampleStyleSheet
from reportlab.platypus import Paragraph, SimpleDocTemplate, Spacer, Table, TableStyle

from auth.permissions import can
from db.base import session_scope
from db.models import User
from services import approvals, fabrics, revisions, testing
from services.fabrics import FabricError

FABRIC_COLUMNS = ["Fabric ID", "Dev. Date", "Buyer", "Buyer Holder", "Fabric Name", "Type",
                  "Construction", "Composition", "Yarn Count", "Gauge", "GSM", "Width (in)",
                  "SL (mm)", "Rev", "Approval"]


def month_counts(dates: list[date]) -> list[dict]:
    """Every month from first to last, including months with nothing."""
    if not dates:
        return []
    year, month = min(dates).year, min(dates).month
    last = (max(dates).year, max(dates).month)
    out = []
    while (year, month) <= last:
        out.append({"Month": f"{year}-{month:02d}",
                    "Fabrics": sum((d.year, d.month) == (year, month) for d in dates)})
        year, month = (year + 1, 1) if month == 12 else (year, month + 1)
    return out


def _count(rows: list[dict], key: str) -> list[dict]:
    totals: dict[str, int] = {}
    for r in rows:
        totals[r[key]] = totals.get(r[key], 0) + 1
    return [{key: k, "Fabrics": v} for k, v in sorted(totals.items(), key=lambda x: (-x[1], x[0]))]


def build(date_from: date | None = None, date_to: date | None = None, buyers=()) -> dict:
    """Filters apply to fabrics; approvals and tests follow the fabrics selected."""
    rows = [r for r in fabrics.library_rows()
            if (not date_from or r["Dev. Date"] >= date_from)
            and (not date_to or r["Dev. Date"] <= date_to)
            and (not buyers or r["Buyer"] in buyers)]
    ids, codes = {r["id"] for r in rows}, {r["Fabric ID"] for r in rows}
    subs = [s for s in approvals.list_submissions() if s["fabric_id"] in ids]
    tests = [t for t in testing.list_tests() if t["Fabric ID"] in codes]
    status = _count([{"Status": r["Approval"].split(" (")[0]} for r in rows], "Status")
    buyer_table = []
    for item in _count(rows, "Buyer"):
        mine = [s for s in subs if s["Buyer"] == item["Buyer"]]
        k = approvals.summary(mine)
        buyer_table.append(item | {"Submissions": k["total"], "Pending": k["pending"],
                                   "Approval %": k["approval_pct"], "Avg days": k["avg_days"]})
    return {"fabrics": rows, "submissions": subs, "tests": tests,
            "approval": approvals.summary(subs), "status": status, "buyers": buyer_table,
            "types": _count(rows, "Type"), "monthly": month_counts([r["Dev. Date"] for r in rows]),
            "failed": [t for t in tests if t["Verdict"] == "Fail"],
            "pending": sorted((s for s in subs if s["Status"] == "Pending"),
                              key=lambda s: -s["Days"])}


def kpis(data: dict) -> list[tuple[str, object]]:
    k = data["approval"]
    dash = lambda v: "-" if v is None else v
    return [("Developed fabrics", len(data["fabrics"])),
            ("Buyers", len(data["buyers"])),
            ("Submissions", k["total"]),
            ("Pending submissions", k["pending"]),
            ("Approval rate % (of decided)", dash(k["approval_pct"])),
            ("Average days to decision", dash(k["avg_days"])),
            ("Oldest pending (days)", dash(k["oldest_pending"])),
            ("Test records", len(data["tests"])),
            ("Failed tests", len(data["failed"]))]


def _require_export(actor_id: int) -> None:
    with session_scope() as s:
        user = s.get(User, actor_id)
        if not user or not user.is_active or not can(user.role, "export"):
            raise FabricError("Only a Manager or Admin can export.")


def _sheet(book, title: str, columns: list[str], rows: list[list]):
    sheet = book.create_sheet(title)
    sheet.append(columns)
    for cell in sheet[1]:
        cell.font = Font(bold=True, color="FFFFFF")
        cell.fill = PatternFill("solid", fgColor="1F4E79")
        cell.alignment = Alignment(wrap_text=True, vertical="center")
    for row in rows:
        sheet.append(row)
        for cell in sheet[sheet.max_row]:
            if isinstance(cell.value, str):
                cell.data_type = "s"       # typed text must never run as an Excel formula
            elif isinstance(cell.value, date):
                cell.number_format = "DD/MM/YYYY"
    for i, name in enumerate(columns, 1):
        longest = max([len(str(name))] + [len(str(r[i - 1] or "")) for r in rows])
        sheet.column_dimensions[get_column_letter(i)].width = min(max(longest + 2, 11), 45)
    sheet.freeze_panes = "B2"
    sheet.auto_filter.ref = sheet.dimensions


def _from_dicts(book, title, columns, rows):
    _sheet(book, title, columns, [[r.get(c) for c in columns] for r in rows])


def excel_report(actor_id: int, data: dict, period: str) -> bytes:
    _require_export(actor_id)
    book = Workbook()
    book.remove(book.active)
    _sheet(book, "Summary", ["Measure", "Value"],
           [["Report date", date.today()], ["Filter", period]] + [list(x) for x in kpis(data)])
    _from_dicts(book, "Fabrics", FABRIC_COLUMNS, data["fabrics"])
    _from_dicts(book, "Buyer-wise",
                ["Buyer", "Fabrics", "Submissions", "Pending", "Approval %", "Avg days"],
                data["buyers"])
    _from_dicts(book, "Monthly", ["Month", "Fabrics"], data["monthly"])
    _from_dicts(book, "Submissions", ["Fabric ID", "Buyer", "Fabric Name", "Rev", "Sample",
                "Submitted", "Status", "Decided", "Days", "Comment"], data["submissions"])
    _from_dicts(book, "Tests", ["Fabric ID", "Buyer", "Rev", "Test", "Method", "Result", "Unit",
                "Min", "Max", "Verdict", "Date", "Lab"], data["tests"])
    out = io.BytesIO()
    book.save(out)
    return out.getvalue()


STYLES = getSampleStyleSheet()


def _para(value, style="BodyText"):
    text = "-" if value is None or value == "" else (
        value.strftime("%d/%m/%Y") if isinstance(value, date) else str(value))
    return Paragraph(escape(text).replace("\n", "<br/>"), STYLES[style])


def _table(header: list[str], rows: list[list], widths=None):
    table = Table([[_para(h, "Heading5") for h in header]]
                  + [[_para(v) for v in row] for row in rows], colWidths=widths, repeatRows=1)
    table.setStyle(TableStyle([("GRID", (0, 0), (-1, -1), 0.4, colors.grey),
                               ("BACKGROUND", (0, 0), (-1, 0), colors.HexColor("#DCE6F0")),
                               ("VALIGN", (0, 0), (-1, -1), "TOP")]))
    return table


def _pdf(story: list, pagesize=A4) -> bytes:
    out = io.BytesIO()

    def footer(canvas, doc):
        canvas.setFont("Helvetica", 8)
        canvas.drawString(36, 20, "Interstoff Fabric Development Library · Confidential")
        canvas.drawRightString(pagesize[0] - 36, 20, f"Page {doc.page}")

    SimpleDocTemplate(out, pagesize=pagesize, leftMargin=36, rightMargin=36, topMargin=36,
                      bottomMargin=36).build(story, onFirstPage=footer, onLaterPages=footer)
    return out.getvalue()


def pdf_report(actor_id: int, data: dict, period: str) -> bytes:
    """Management summary. Full detail is in the Excel report."""
    _require_export(actor_id)
    story = [_para("Fabric Development Summary", "Title"),
             _para(f"Report date {date.today():%d/%m/%Y} · {period}"),
             _table(["Measure", "Value"], [list(x) for x in kpis(data)], [200, 100]),
             Spacer(1, 12), _para("Buyer-wise development", "Heading2"),
             _table(["Buyer", "Fabrics", "Submissions", "Pending", "Approval %", "Avg days"],
                    [[b[k] for k in ("Buyer", "Fabrics", "Submissions", "Pending", "Approval %",
                                     "Avg days")] for b in data["buyers"]]),
             _para("Monthly development", "Heading2"),
             _table(["Month", "Fabrics"], [[m["Month"], m["Fabrics"]] for m in data["monthly"]],
                    [120, 80])]
    if data["pending"]:
        story += [_para("Pending submissions, oldest first", "Heading2"),
                  _table(["Fabric ID", "Buyer", "Sample", "Submitted", "Days"],
                         [[p[k] for k in ("Fabric ID", "Buyer", "Sample", "Submitted", "Days")]
                          for p in data["pending"]])]
    if data["failed"]:
        story += [_para("Failed tests", "Heading2"),
                  _table(["Fabric ID", "Rev", "Test", "Result", "Unit", "Min", "Max"],
                         [[t[k] for k in ("Fabric ID", "Rev", "Test", "Result", "Unit", "Min",
                                          "Max")] for t in data["failed"]])]
    return _pdf(story)


def fabric_sheet(actor_id: int, fabric_id: int) -> bytes:
    """One-fabric specification sheet (latest revision) with its test results."""
    _require_export(actor_id)
    f = fabrics.get_fabric(fabric_id)
    if not f or f["is_deleted"]:
        raise FabricError("This fabric is not available.")
    r = revisions.list_revisions(fabric_id)[-1]
    info = [("Buyer", f["buyer"]), ("Buyer Holder", f["buyer_holder"]), ("Fabric Type", f["fabric_type"]),
            ("Revision", r["rev_no"]), ("Developer", r["developer"])]
    info += [(revisions.LABELS[k], r[k]) for k in revisions.LABELS]
    story = [_para(f"{f['fabric_code']} · {f['fabric_name']}", "Title"),
             _table(["Parameter", "Value"], [list(x) for x in info], [160, 360]),
             _para("Yarn details", "Heading2"),
             _table(["Yarn Count", "System", "Fibre", "%", "Yarn SL (mm)"],
                    [[y[k] for k in revisions.YARN_FIELDS] for y in r["yarns"]])]
    if r["wash"]:
        story += [_para("Wash results", "Heading2"),
                  _table(["Parameter", "Unit", "Before", "After"],
                         [[n, revisions.WASH[n][0], *r["wash"][n]]
                          for n in revisions.WASH if n in r["wash"]])]
    tests = [t for t in testing.list_tests(fabric_id) if t["Rev"] == r["rev_no"]]
    if tests:
        story += [_para("Test results for this revision", "Heading2"),
                  _table(["Test", "Result", "Unit", "Min", "Max", "Verdict", "Date"],
                         [[t[k] for k in ("Test", "Result", "Unit", "Min", "Max", "Verdict", "Date")]
                          for t in tests])]
    return _pdf(story)
````

## services/revisions.py

````python
"""Module B (technical specification) and Module C (revision history)."""
from datetime import date
from decimal import Decimal

from sqlalchemy import delete, select
from sqlalchemy.orm import selectinload

from auth.permissions import ENGINEER, can_edit_revision
from db.base import session_scope
from db.models import Fabric, FabricRevision, FabricYarn, WashResult
from services.fabrics import TECHNICAL, FabricError, _actor

PROCESS = ("dyeing_process", "finishing_route", "chemical_refs")
# parameter: (unit, has a before-wash value, lowest, highest)
WASH = {"GSM": ("g/m2", True, 50, 800), "Width": ("inch", True, 5, 130),
        "Shrinkage length": ("%", False, -30, 30), "Shrinkage width": ("%", False, -30, 30),
        "Spirality": ("%", False, -30, 30)}
YARN_FIELDS = ("yarn_count", "count_system", "fibre", "percentage", "stitch_length")


def list_revisions(fabric_id: int) -> list[dict]:
    query = (select(FabricRevision).where(FabricRevision.fabric_id == fabric_id)
             .order_by(FabricRevision.rev_no)
             .options(selectinload(FabricRevision.developer), selectinload(FabricRevision.yarns),
                      selectinload(FabricRevision.wash_results)))
    with session_scope() as s:
        out = []
        for r in s.scalars(query):
            item = {k: getattr(r, k) for k in TECHNICAL + PROCESS}
            item |= {"rev_no": r.rev_no, "developer": r.developer.name, "developer_id": r.developer_id,
                     "change_note": r.change_note, "is_locked": r.is_locked,
                     "yarns": [{k: getattr(y, k) for k in YARN_FIELDS}
                               for y in sorted(r.yarns, key=lambda y: y.id)],
                     "wash": {w.parameter: (w.before_value, w.after_value) for w in r.wash_results}}
            out.append(item)
        return out


def _fabric_and_latest(s, fabric_id: int, expected_rev: int):
    fabric = s.get(Fabric, fabric_id, with_for_update=True)
    if not fabric or fabric.is_deleted:
        raise FabricError("This fabric no longer exists.")
    latest = fabric.revisions[-1]
    if latest.rev_no != expected_rev:
        raise FabricError("Someone added a newer revision. Reload the fabric and try again.")
    return fabric, latest


def create_revision(actor_id: int, fabric_id: int, from_rev: int, change_note: str,
                    rev_date: date) -> int:
    """Copies the latest specification into a new draft and locks the old one.
    Wash results are measurements, so they are not copied."""
    note = (change_note or "").strip()
    if not note:
        raise FabricError("Write what is changing and why.")
    with session_scope(actor_id) as s:
        user = _actor(s, actor_id)
        fabric, old = _fabric_and_latest(s, fabric_id, from_rev)
        if user.role == ENGINEER and not old.is_locked and old.developer_id != user.id:
            raise FabricError("The latest revision is another engineer's draft. Ask your Manager.")
        if not rev_date or rev_date > date.today() or rev_date < old.rev_date:
            raise FabricError("Revision date must be between the previous revision date and today.")
        new = FabricRevision(fabric_id=fabric.id, rev_no=old.rev_no + 1, developer_id=user.id,
                             change_note=note, **{k: getattr(old, k) for k in TECHNICAL + PROCESS
                                                  if k != "rev_date"}, rev_date=rev_date)
        s.add(new)
        s.flush()
        s.add_all(FabricYarn(revision_id=new.id, **{k: getattr(y, k) for k in YARN_FIELDS})
                  for y in sorted(old.yarns, key=lambda y: y.id))
        if not old.is_locked:
            old.is_locked = True
        return new.rev_no


def save_specification(actor_id: int, fabric_id: int, rev_no: int, process: dict,
                       wash: dict) -> None:
    """wash = {parameter: (before, after)}; None means not measured."""
    cleaned = {}
    for name, (before, after) in wash.items():
        if name not in WASH:
            raise FabricError("Unknown wash parameter.")
        _, has_before, low, high = WASH[name]
        before = before if has_before else None
        for value in (before, after):
            if value is not None and not low <= float(value) <= high:
                raise FabricError(f"{name} must be between {low} and {high}.")
        pair = tuple(None if v is None else Decimal(str(v)).quantize(Decimal("0.01"))
                     for v in (before, after))
        if pair != (None, None):
            cleaned[name] = pair
    with session_scope(actor_id) as s:
        user = _actor(s, actor_id)
        _, rev = _fabric_and_latest(s, fabric_id, rev_no)
        if not can_edit_revision(user.role, user.id, rev.developer_id, rev.is_locked):
            raise FabricError("You cannot edit this record. It is locked or not your draft.")
        for field in PROCESS:
            setattr(rev, field, (process.get(field) or "").strip() or None)
        current = {w.parameter: (w.before_value, w.after_value) for w in rev.wash_results}
        if current != cleaned:
            s.execute(delete(WashResult).where(WashResult.revision_id == rev.id))
            s.add_all(WashResult(revision_id=rev.id, parameter=name, before_value=b,
                                 after_value=a, unit=WASH[name][0])
                      for name, (b, a) in cleaned.items())


LABELS = {"rev_date": "Revision date", "construction": "Construction", "composition": "Composition",
          "gsm": "GSM (g/m²)", "finished_width": "Finished width (inch)",
          "machine_gauge": "Machine gauge", "machine_dia": "Machine dia (inch)",
          "stitch_length": "Stitch length (mm)", "dyeing_process": "Dyeing process",
          "finishing_route": "Finishing route", "chemical_refs": "Chemical / special finishing"}


def _text(value) -> str:
    if value is None or value == "":
        return "Not entered"
    if isinstance(value, date):
        return value.strftime("%d/%m/%Y")
    return str(value)


def _yarn_text(yarns: list[dict]) -> str:
    return "; ".join(f"{y['yarn_count']} {y['count_system']} {y['fibre']} {y['percentage']:g}%"
                     + (f" SL {y['stitch_length']}" if y["stitch_length"] else "") for y in yarns)


def compare(old: dict, new: dict) -> list[dict]:
    """Side by side rows. 'Difference' is filled only when both values are numbers."""
    pairs = [(label, old[key], new[key]) for key, label in LABELS.items()]
    pairs.append(("Yarn details", _yarn_text(old["yarns"]), _yarn_text(new["yarns"])))
    for name, (unit, has_before, *_) in WASH.items():
        a, b = old["wash"].get(name, (None, None)), new["wash"].get(name, (None, None))
        if has_before:
            pairs.append((f"{name} before wash ({unit})", a[0], b[0]))
        pairs.append((f"{name} after wash ({unit})", a[1], b[1]))
    rows = []
    for label, a, b in pairs:
        numbers = all(isinstance(v, (int, Decimal)) for v in (a, b))
        rows.append({"Parameter": label, f"Rev {old['rev_no']}": _text(a),
                     f"Rev {new['rev_no']}": _text(b),
                     "Difference": f"{b - a:+g}" if numbers and a != b else "",
                     "Changed": "Yes" if a != b else ""})
    return rows
````

## services/search.py

````python
"""Module G: smart search and similar-fabric matching on each fabric's latest revision."""
import re

PAIR = re.compile(r"(\d+(?:\.\d+)?)\s*%\s*([^\d%,+/&;]+)")


def norm(text) -> str:
    """'Single-Jersey ' and 'single  jersey' are the same."""
    return " ".join(str(text or "").lower().replace("-", " ").split())


def composition_key(text):
    """Order and punctuation do not matter: '5% Elastane, 95% Cotton' = '95% cotton 5% elastane'."""
    pairs = [(float(p), norm(f)) for p, f in PAIR.findall(str(text or ""))]
    return tuple(sorted(pairs)) if pairs else norm(text)


def yarn_counts(text) -> list[str]:
    """'30/1 Ne + 20 Denier' -> ['30/1 ne', '20 denier']"""
    return sorted(norm(part) for part in str(text or "").split(" + ") if part.strip())


def has_count(row_text, wanted: str) -> bool:
    """'30' finds 30/1 and 30/2; '30/1' finds only 30/1. It never finds 130."""
    wanted = norm(wanted)
    for item in yarn_counts(row_text):
        count = item.split(" ")[0]
        if wanted in (item, count) or ("/" not in wanted and count.split("/")[0] == wanted):
            return True
    return False


def search(rows: list[dict], fabric_id="", buyers=(), types=(), constructions=(), composition="",
           count="", gsm_from=None, gsm_to=None, approved_only=False) -> list[dict]:
    """All filled criteria must match. rows come from fabrics.library_rows()."""
    words = norm(composition).split()
    out = []
    for r in rows:
        if (fabric_id and norm(fabric_id) not in norm(r["Fabric ID"])
                or buyers and r["Buyer"] not in buyers
                or types and r["Type"] not in types
                or constructions and norm(r["Construction"]) not in {norm(c) for c in constructions}
                or any(w not in norm(r["Composition"]) for w in words)
                or count and not has_count(r["Yarn Count"], count)
                or gsm_from is not None and r["GSM"] < gsm_from
                or gsm_to is not None and r["GSM"] > gsm_to
                or approved_only and not r["Approval"].startswith("Approved")):
            continue
        out.append(r)
    return out


def similar(rows: list[dict], target: dict, tolerance_pct: float = 5,
            min_points: int = 1) -> tuple[list[dict], int]:
    """One point for each matching parameter. Parameters left blank in the target are ignored.
    Returns (matches, maximum points). Best first; equal points are ordered by closest GSM."""
    checks = {}
    if target.get("Type"):
        checks["Type"] = lambda r: r["Type"] == target["Type"]
    if target.get("Construction"):
        checks["Construction"] = lambda r: norm(r["Construction"]) == norm(target["Construction"])
    if target.get("Composition"):
        checks["Composition"] = lambda r: (composition_key(r["Composition"])
                                           == composition_key(target["Composition"]))
    if target.get("Yarn Count"):
        checks["Yarn Count"] = lambda r: yarn_counts(r["Yarn Count"]) == yarn_counts(target["Yarn Count"])
    if target.get("Gauge"):
        checks["Gauge"] = lambda r: r["Gauge"] == target["Gauge"]
    gsm = target.get("GSM")
    if gsm:
        checks["GSM"] = lambda r: abs(r["GSM"] - gsm) * 100 <= gsm * tolerance_pct
    found = []
    for r in rows:
        if r["id"] == target.get("id"):
            continue
        hits = [name for name, check in checks.items() if check(r)]
        if len(hits) >= max(min_points, 1):
            found.append(r | {"Score": f"{len(hits)}/{len(checks)}", "Matched": ", ".join(hits),
                              "GSM diff": r["GSM"] - gsm if gsm else None, "_points": len(hits)})
    found.sort(key=lambda r: (-r["_points"], abs(r["GSM diff"] or 0), r["Fabric ID"]))
    return found, len(checks)
````

## services/testing.py

````python
"""Module E: testing records and laboratory reports."""
from datetime import date
from decimal import Decimal

from sqlalchemy import select

from auth.permissions import can
from db.base import session_scope
from db.models import Attachment, Buyer, Fabric, FabricRevision, TestRecord
from services.fabrics import FabricError, _actor
from storage import files

# test: (allowed units, lowest, highest). Limits only catch typing mistakes.
TESTS = {"GSM": (("g/m2",), 50, 800),
         "Shrinkage length": (("%",), -30, 30), "Shrinkage width": (("%",), -30, 30),
         "Color fastness to washing": (("grade",), 1, 5),
         "Color fastness to rubbing (dry)": (("grade",), 1, 5),
         "Color fastness to rubbing (wet)": (("grade",), 1, 5),
         "Color fastness to perspiration": (("grade",), 1, 5),
         "Color fastness to light": (("grade",), 1, 8),
         "Pilling": (("grade",), 1, 5),
         "Bursting strength": (("kPa", "psi", "kgf/cm2"), 0, 10000)}


def verdict(result, min_req, max_req) -> str | None:
    """No requirement entered means no Pass/Fail. The software never assumes a standard."""
    if min_req is None and max_req is None:
        return None
    ok = (min_req is None or result >= min_req) and (max_req is None or result <= max_req)
    return "Pass" if ok else "Fail"


def _decimal(value):
    return None if value is None else Decimal(str(value)).quantize(Decimal("0.01"))


def _report(data: bytes | None):
    if not data:
        return None
    try:
        return files.clean_report(data)
    except ValueError as e:
        raise FabricError(str(e)) from None


def _attach(s, record: TestRecord, report, code: str) -> str:
    content, ext = report
    key = files.save(content, ext)
    s.add(Attachment(revision_id=record.revision_id, test_id=record.id, kind="lab report",
                     file_name=f"{code}_test{record.id}.{ext}", storage_key=key))
    return key


def add_test(actor_id: int, fabric_id: int, rev_no: int, data: dict,
             report: bytes | None = None) -> None:
    """Allowed on locked revisions too: a new result changes no existing value."""
    if data.get("test_type") not in TESTS:
        raise FabricError("Select a test.")
    units, low, high = TESTS[data["test_type"]]
    if data.get("unit") not in units:
        raise FabricError(f"Unit for this test must be: {', '.join(units)}.")
    if data.get("result") is None:
        raise FabricError("Enter the test result.")
    result, lo, hi = (_decimal(data.get(k)) for k in ("result", "min_req", "max_req"))
    for value in (result, lo, hi):
        if value is not None and not low <= value <= high:
            raise FabricError(f"Values for {data['test_type']} must be between {low} and {high}.")
    if lo is not None and hi is not None and lo > hi:
        raise FabricError("Minimum requirement is higher than maximum.")
    method, lab = (data.get("method") or "").strip(), (data.get("lab") or "").strip()
    if len(method) > 60 or len(lab) > 100:
        raise FabricError("Test method (60) or lab name (100) is too long.")
    checked, key = _report(report), None
    try:
        with session_scope(actor_id) as s:
            _actor(s, actor_id)
            fabric = s.get(Fabric, fabric_id, with_for_update=True)
            if not fabric or fabric.is_deleted:
                raise FabricError("This fabric no longer exists.")
            rev = next((r for r in fabric.revisions if r.rev_no == rev_no), None)
            if not rev:
                raise FabricError("Revision not found.")
            on = data.get("test_date")
            if not on or not rev.rev_date <= on <= date.today():
                raise FabricError("Testing date must be between the revision date and today.")
            record = TestRecord(revision_id=rev.id, test_type=data["test_type"], unit=data["unit"],
                                method=method or None, lab=lab or None, result=result,
                                min_req=lo, max_req=hi, verdict=verdict(result, lo, hi), test_date=on)
            s.add(record)
            s.flush()
            if checked:
                key = _attach(s, record, checked, fabric.fabric_code)
    except Exception:
        if key:
            files.remove(key)
        raise


def attach_report(actor_id: int, test_id: int, report: bytes) -> None:
    checked, key = _report(report), None
    if not checked:
        raise FabricError("Choose a report file.")
    try:
        with session_scope(actor_id) as s:
            _actor(s, actor_id)
            record = s.get(TestRecord, test_id)
            if not record or record.is_deleted:
                raise FabricError("Test record not found.")
            fabric = s.get(FabricRevision, record.revision_id).fabric
            if fabric.is_deleted:
                raise FabricError("This fabric no longer exists.")
            key = _attach(s, record, checked, fabric.fabric_code)
    except Exception:
        if key:
            files.remove(key)
        raise


def set_removed(actor_id: int, test_id: int, removed: bool) -> None:
    with session_scope(actor_id) as s:
        user = _actor(s, actor_id)
        if not can(user.role, "delete_any" if removed else "restore"):
            raise FabricError("Your role cannot do this.")
        record = s.get(TestRecord, test_id)
        if not record:
            raise FabricError("Test record not found.")
        record.is_deleted = removed


def list_tests(fabric_id: int | None = None, include_removed: bool = False) -> list[dict]:
    query = (select(TestRecord, FabricRevision.rev_no, Fabric, Buyer.name)
             .join(FabricRevision, FabricRevision.id == TestRecord.revision_id)
             .join(Fabric, Fabric.id == FabricRevision.fabric_id)
             .join(Buyer, Buyer.id == Fabric.buyer_id)
             .where(~Fabric.is_deleted).order_by(TestRecord.test_date, TestRecord.id))
    if fabric_id:
        query = query.where(Fabric.id == fabric_id)
    if not include_removed:
        query = query.where(~TestRecord.is_deleted)
    number = lambda v: None if v is None else float(v)
    with session_scope() as s:
        found = list(s.execute(query))
        reports: dict[int, list] = {}
        for a in s.scalars(select(Attachment).where(
                Attachment.test_id.in_([t.id for t, *_ in found])).order_by(Attachment.id)):
            reports.setdefault(a.test_id, []).append((a.file_name, a.storage_key))
        return [{"id": t.id, "Fabric ID": f.fabric_code, "Buyer": buyer, "Rev": rev,
                 "Test": t.test_type, "Method": t.method or "", "Result": number(t.result),
                 "Unit": t.unit, "Min": number(t.min_req), "Max": number(t.max_req),
                 "Verdict": t.verdict or "No requirement", "Date": t.test_date, "Lab": t.lab or "",
                 "reports": reports.get(t.id, []), "removed": t.is_deleted}
                for t, rev, f, buyer in found]
````

## services/users.py

````python
import re
import time

from sqlalchemy import func, select

from auth.permissions import ADMIN, can
from auth.security import hash_password, verify_password
from db.base import session_scope
from db.models import User
from db.models.core import ROLES

MAX_TRIES, LOCK_SECONDS = 5, 300
_failures: dict[str, list[float]] = {}


class UserError(ValueError):
    """A message that is safe to show on screen."""


def authenticate(email: str, password: str) -> User | None:
    email = email.strip().lower()
    recent = [t for t in _failures.get(email, []) if time.time() - t < LOCK_SECONDS]
    if len(recent) >= MAX_TRIES:
        raise UserError("Too many failed attempts. Try again in 5 minutes.")
    with session_scope() as s:
        user = s.scalar(select(User).where(User.email == email))
    if user and user.is_active and verify_password(password, user.password_hash):
        _failures.pop(email, None)
        return user
    _failures[email] = recent + [time.time()]
    return None


def get_user(user_id: int) -> User | None:
    with session_scope() as s:
        return s.get(User, user_id)


def list_users() -> list[User]:
    with session_scope() as s:
        return list(s.scalars(select(User).order_by(User.name)))


def _require_admin(s, actor_id):
    actor = s.get(User, actor_id)
    if not actor or not actor.is_active or not can(actor.role, "manage_users"):
        raise UserError("Only an Admin can manage users.")


def create_user(actor_id: int, name: str, email: str, password: str, role: str) -> None:
    name, email = name.strip(), email.strip().lower()
    if not name or not re.fullmatch(r"[^@\s]+@[^@\s]+\.[^@\s]+", email):
        raise UserError("Enter a name and a valid email address.")
    if role not in ROLES:
        raise UserError("Select a valid role.")
    with session_scope(actor_id) as s:
        _require_admin(s, actor_id)
        if s.scalar(select(User.id).where(User.email == email)):
            raise UserError("This email is already registered.")
        try:
            hashed = hash_password(password)
        except ValueError as e:
            raise UserError(str(e)) from None
        s.add(User(name=name, email=email, password_hash=hashed, role=role))


def update_user(actor_id: int, user_id: int, role: str, is_active: bool,
                new_password: str = "") -> None:
    if role not in ROLES:
        raise UserError("Select a valid role.")
    with session_scope(actor_id) as s:
        _require_admin(s, actor_id)
        user = s.get(User, user_id)
        if not user:
            raise UserError("User not found.")
        if user.role == ADMIN and user.is_active and (role != ADMIN or not is_active):
            admins = s.scalar(select(func.count()).select_from(User)
                              .where(User.role == ADMIN, User.is_active))
            if admins <= 1:
                raise UserError("The last active Admin cannot be removed.")
        user.role, user.is_active = role, is_active
        if new_password:
            try:
                user.password_hash = hash_password(new_password)
            except ValueError as e:
                raise UserError(str(e)) from None


def change_own_password(user_id: int, current: str, new: str) -> None:
    with session_scope(user_id) as s:
        user = s.get(User, user_id)
        if not verify_password(current, user.password_hash):
            raise UserError("Current password is wrong.")
        try:
            user.password_hash = hash_password(new)
        except ValueError as e:
            raise UserError(str(e)) from None
````

## storage/__init__.py

(empty file)

## storage/files.py

````python
"""Swatch images are checked, re-encoded and saved under random names."""
import io
import uuid
from pathlib import Path

from PIL import Image, ImageOps, UnidentifiedImageError

from config.settings import storage_dir

MAX_BYTES = 5 * 1024 * 1024


def clean_image(data: bytes) -> bytes:
    if len(data) > MAX_BYTES:
        raise ValueError("Image is larger than 5 MB.")
    try:
        with Image.open(io.BytesIO(data)) as img:
            if img.format not in ("JPEG", "PNG"):
                raise ValueError("Only JPG or PNG images are allowed.")
            img = ImageOps.exif_transpose(img).convert("RGB")
            img.thumbnail((1600, 1600))
            out = io.BytesIO()
            img.save(out, "JPEG", quality=90)
            return out.getvalue()
    except (UnidentifiedImageError, OSError, Image.DecompressionBombError):
        raise ValueError("The file is not a readable image.") from None


MAX_REPORT = 10 * 1024 * 1024


def clean_report(data: bytes) -> tuple[bytes, str]:
    """Returns (content, extension). PDFs are only ever offered as downloads."""
    if len(data) > MAX_REPORT:
        raise ValueError("Report is larger than 10 MB.")
    if data.startswith(b"%PDF-"):
        return data, "pdf"
    try:
        return clean_image(data), "jpg"
    except ValueError:
        raise ValueError("Report must be a PDF, JPG or PNG (images up to 5 MB).") from None


def save(data: bytes, extension: str = "jpg") -> str:
    folder = Path(storage_dir())
    folder.mkdir(parents=True, exist_ok=True)
    key = f"{uuid.uuid4().hex}.{extension}"
    (folder / key).write_bytes(data)
    return key


def load(key: str) -> bytes | None:
    path = Path(storage_dir()) / Path(key).name
    return path.read_bytes() if path.is_file() else None


def remove(key: str) -> None:
    (Path(storage_dir()) / Path(key).name).unlink(missing_ok=True)
````

## tests/__init__.py

(empty file)

## tests/test_deployment.py

````python
"""Excel import, backup and restore."""
import io
from datetime import date

import pytest
from alembic import command
from alembic.config import Config
from openpyxl import load_workbook
from sqlalchemy import text
from sqlalchemy.exc import DBAPIError

from tests.test_module_a import DATA, YARN, database, png, uid  # noqa: F401
from db.base import session_scope
from services import approvals, backup, excel_io, fabrics, revisions, users
from services.fabrics import FabricError
from storage import files

ROW = {"Buyer Name": "Import Buyer", "Buyer Holder": "H", "Fabric Name": "Imported Tee",
       "Fabric Type": "solid", "Construction": "Single Jersey", "Composition": "100% Cotton",
       "GSM": 160, "Finished Width (inch)": 72, "Development Date": "05/02/2025",
       "Yarn 1 Count": "30/1", "Yarn 1 System": "ne", "Yarn 1 Fibre": "Cotton", "Yarn 1 %": 100}


def workbook(*rows, percent_format=False):
    book = load_workbook(io.BytesIO(excel_io.template()))
    sheet = book["Fabrics"]
    for n, row in enumerate(rows, 2):
        for header, value in row.items():
            cell = sheet.cell(n, excel_io.HEADERS.index(header) + 1, value)
            if percent_format and header.endswith("%"):
                cell.number_format = "0%"
    out = io.BytesIO()
    book.save(out)
    return out.getvalue()


def test_import_is_all_or_nothing():
    before = len(fabrics.library_rows())
    bad = workbook(ROW, ROW | {"Fabric Name": "B", "GSM": "abc"},
                   ROW | {"Fabric Name": "C", "Yarn 1 %": 90}, ROW)
    ready, problems = excel_io.check_file(bad)
    assert len(ready) == 1 and [p[:6] for p in problems] == ["Row 3:", "Row 4:", "Row 5:"]
    with pytest.raises(FabricError, match="Nothing was imported"):
        excel_io.import_file(uid("Admin"), bad)
    assert len(fabrics.library_rows()) == before


def test_import_good_file_then_refuses_duplicate():
    good = workbook(ROW, ROW | {"Fabric Name": "Second", "Yarn 1 %": 1}, percent_format=False)
    with pytest.raises(FabricError):                       # 1% does not total 100
        excel_io.import_file(uid("Admin"), good)
    good = workbook(ROW | {"Yarn 1 %": 1}, percent_format=True)   # Excel 100% cell
    codes = excel_io.import_file(uid("R&D Manager"), good)
    assert codes == ["FDL-2025-0001"]
    assert excel_io.check_file(good)[1][0].endswith("earlier in the file.")
    with pytest.raises(FabricError, match="Manager or Admin"):
        excel_io.import_file(uid("R&D Engineer"), workbook(ROW | {"Fabric Name": "Z"}))
    with pytest.raises(FabricError, match="readable"):
        excel_io.check_file(b"not excel")


def test_backup_and_restore_round_trip(tmp_path, monkeypatch):
    admin, owner = uid("Admin"), uid("R&D Engineer")
    fid = fabrics.create_fabric(owner, DATA, YARN, png())
    revisions.save_specification(owner, fid, 0, {"dyeing_process": "বাংলা"}, {"GSM": (160, 165)})
    approvals.submit(owner, fid, 0, "Lab sample", date.today())       # locks the revision
    with pytest.raises(backup.BackupError, match="Only an Admin"):
        backup.create_backup(uid("R&D Manager"))
    before = (fabrics.library_rows(), revisions.list_revisions(fid))
    swatch = files.load(fabrics.get_fabric(fid)["swatch"])
    content = backup.create_backup(admin)
    with pytest.raises(backup.BackupError, match="not empty"):
        backup.restore_backup(content)

    config = Config("alembic.ini")
    command.downgrade(config, "base")
    command.upgrade(config, "head")
    monkeypatch.setenv("STORAGE_DIR", str(tmp_path))
    backup.restore_backup(content)
    assert (fabrics.library_rows(), revisions.list_revisions(fid)) == before
    assert files.load(fabrics.get_fabric(fid)["swatch"]) == swatch
    assert users.authenticate("admin@t.example", "Passw0rd!")
    with pytest.raises(DBAPIError, match="locked"), session_scope() as s:   # protection is back on
        s.execute(text("DELETE FROM fabric_yarns WHERE revision_id IN "
                       "(SELECT id FROM fabric_revisions WHERE is_locked)"))
    fabrics.create_fabric(owner, DATA | {"fabric_name": "After restore"}, YARN)   # IDs continue


@pytest.mark.parametrize("page,name", [("pages/import_export.py", "R&D Manager"),
                                       ("pages/admin.py", "Admin")])
def test_screens(page, name):
    from streamlit.testing.v1 import AppTest
    app = AppTest.from_file("../app.py", default_timeout=60)
    app.session_state["user_id"] = uid(name)
    app.run()
    app.switch_page(page).run()
    assert not app.exception and not app.error
````

## tests/test_module_a.py

````python
"""Module A. Uses the same throwaway TEST_DATABASE_URL, which is wiped."""
import io
import os
from datetime import date, timedelta

import pytest

URL = os.getenv("TEST_DATABASE_URL")
if not URL:
    pytest.skip("TEST_DATABASE_URL not set", allow_module_level=True)
os.environ["DATABASE_URL"] = URL

from alembic import command  # noqa: E402
from alembic.config import Config  # noqa: E402
from PIL import Image  # noqa: E402
from sqlalchemy import select  # noqa: E402

from auth.security import hash_password  # noqa: E402
from db.base import session_scope  # noqa: E402
from db.models import FabricRevision, User  # noqa: E402
from services import fabrics  # noqa: E402
from services.fabrics import FabricError  # noqa: E402
from storage import files  # noqa: E402

YARN = [{"yarn_count": "30/1", "count_system": "Ne", "fibre": "Cotton", "percentage": 100.0,
         "stitch_length": float("nan")}]
DATA = {"buyer": "Test Buyer", "buyer_holder": "Holder", "fabric_name": "Tee", "fabric_type": "Solid",
        "construction": "Single Jersey", "composition": "100% Cotton", "gsm": 160,
        "finished_width": 72.0, "machine_gauge": 24, "machine_dia": 30, "stitch_length": 2.7,
        "rev_date": date(2026, 3, 1)}


@pytest.fixture(scope="module", autouse=True)
def database(tmp_path_factory):
    os.environ["STORAGE_DIR"] = str(tmp_path_factory.mktemp("files"))
    config = Config("alembic.ini")
    command.downgrade(config, "base")
    command.upgrade(config, "head")
    with session_scope() as s:
        for role in ("Admin", "R&D Manager", "R&D Engineer", "Other"):
            s.add(User(name=role, email=f"{role}@t.example".lower(),
                       password_hash=hash_password("Passw0rd!"),
                       role="R&D Engineer" if role == "Other" else role))
    yield
    command.downgrade(config, "base")


def uid(name):
    with session_scope() as s:
        return s.scalar(select(User.id).where(User.name == name))


def png():
    out = io.BytesIO()
    Image.new("RGB", (40, 30), "navy").save(out, "PNG")
    return out.getvalue()


def test_create_with_swatch_and_reuse_buyer():
    first = fabrics.create_fabric(uid("R&D Engineer"), DATA, YARN, png())
    second = fabrics.create_fabric(uid("R&D Engineer"), DATA | {"buyer": "test  buyer"}, YARN)
    saved = fabrics.get_fabric(first)
    assert saved["fabric_code"] == "FDL-2026-0001" and files.load(saved["swatch"])
    assert fabrics.get_fabric(second)["fabric_code"] == "FDL-2026-0002"
    assert fabrics.buyer_names() == ["Test Buyer"]


@pytest.mark.parametrize("change,yarns,message", [
    ({"buyer": ""}, YARN, "Buyer Name"),
    ({"gsm": None}, YARN, "GSM is required"),
    ({"rev_date": date.today() + timedelta(1)}, YARN, "future"),
    ({}, [YARN[0] | {"percentage": 90.0}], "total 100"),
    ({}, [], "at least one yarn"),
])
def test_bad_input_is_refused(change, yarns, message):
    before = len(fabrics.library_rows())
    with pytest.raises(FabricError, match=message):
        fabrics.create_fabric(uid("Admin"), DATA | change, yarns)
    assert len(fabrics.library_rows()) == before


def test_fake_image_is_refused():
    with pytest.raises(FabricError, match="not a readable image"):
        fabrics.create_fabric(uid("Admin"), DATA, YARN, b"<script>not an image</script>")


def test_edit_delete_restore_rules():
    owner, other = uid("R&D Engineer"), uid("Other")
    fid = fabrics.create_fabric(owner, DATA, YARN)
    fabrics.update_fabric(owner, fid, DATA | {"gsm": 170}, [YARN[0] | {"yarn_count": "28/1"}])
    saved = fabrics.get_fabric(fid)
    assert saved["gsm"] == 170 and saved["yarns"][0]["yarn_count"] == "28/1"
    with pytest.raises(FabricError):
        fabrics.update_fabric(other, fid, DATA, YARN)
    with pytest.raises(FabricError):
        fabrics.set_deleted(other, fid, True)
    fabrics.set_deleted(owner, fid, True)
    assert fid not in [r["id"] for r in fabrics.library_rows()]
    with pytest.raises(FabricError, match="Only an Admin"):
        fabrics.set_deleted(uid("R&D Manager"), fid, False)
    fabrics.set_deleted(uid("Admin"), fid, False)
    assert fid in [r["id"] for r in fabrics.library_rows()]


def test_locked_record_cannot_be_edited():
    owner = uid("R&D Engineer")
    fid = fabrics.create_fabric(owner, DATA, YARN)
    with session_scope() as s:
        s.scalar(select(FabricRevision).where(FabricRevision.fabric_id == fid)).is_locked = True
    with pytest.raises(FabricError, match="locked"):
        fabrics.update_fabric(uid("Admin"), fid, DATA, YARN)
    with pytest.raises(FabricError):
        fabrics.set_deleted(owner, fid, True)


def test_add_screen_saves_a_fabric():
    from streamlit.testing.v1 import AppTest
    app = AppTest.from_file("../app.py", default_timeout=60)
    app.session_state["user_id"] = uid("Admin")
    app.run()
    app.switch_page("pages/library.py").run()
    next(b for b in app.button if b.label == "+ Add fabric").click().run()
    assert not app.exception and app.title[0].value == "Add fabric"
````

## tests/test_module_bc.py

````python
"""Modules B and C. Reuses the Module A fixtures and throwaway database."""
from datetime import date
from decimal import Decimal

import pytest

from tests.test_module_a import DATA, YARN, database, png, uid  # noqa: F401
from services import fabrics, revisions
from services.fabrics import FabricError

PROCESS = {"dyeing_process": "Reactive", "finishing_route": "Stenter > Compactor", "chemical_refs": ""}
WASH = {"GSM": (160, 168), "Width": (72, 70), "Shrinkage length": (None, -4.5),
        "Spirality": (None, None)}


def new_fabric():
    return fabrics.create_fabric(uid("R&D Engineer"), DATA, YARN, png())


def test_specification_saved_and_validated():
    owner, fid = uid("R&D Engineer"), new_fabric()
    revisions.save_specification(owner, fid, 0, PROCESS, WASH)
    saved = revisions.list_revisions(fid)[0]
    assert saved["wash"]["GSM"] == (Decimal("160"), Decimal("168"))
    assert saved["chemical_refs"] is None and "Spirality" not in saved["wash"]
    with pytest.raises(FabricError, match="between"):
        revisions.save_specification(owner, fid, 0, PROCESS, {"Spirality": (None, 80)})
    with pytest.raises(FabricError, match="not your draft"):
        revisions.save_specification(uid("Other"), fid, 0, PROCESS, WASH)


def test_new_revision_preserves_history():
    owner, fid = uid("R&D Engineer"), new_fabric()
    revisions.save_specification(owner, fid, 0, PROCESS, WASH)
    assert revisions.create_revision(owner, fid, 0, "Increase GSM", date.today()) == 1
    fabrics.update_fabric(owner, fid, DATA | {"gsm": 180, "rev_date": date.today()}, YARN, rev_no=1)
    old, new = revisions.list_revisions(fid)
    assert old["is_locked"] and old["gsm"] == 160 and old["wash"]
    assert new["gsm"] == 180 and new["wash"] == {} and new["dyeing_process"] == "Reactive"
    assert fabrics.get_fabric(fid)["swatch"]          # earlier swatch still shown
    rows = {r["Parameter"]: r for r in revisions.compare(old, new)}
    assert rows["GSM (g/m²)"]["Difference"] == "+20" and rows["Construction"]["Changed"] == ""
    with pytest.raises(FabricError, match="newer revision"):
        revisions.create_revision(owner, fid, 0, "Double click", date.today())
    with pytest.raises(FabricError, match="newer revision"):
        revisions.save_specification(owner, fid, 0, PROCESS, WASH)
    with pytest.raises(FabricError, match="Manager or Admin"):
        fabrics.update_fabric(owner, fid, DATA | {"fabric_name": "Renamed",
                                                   "rev_date": date.today()}, YARN, rev_no=1)


def test_revision_rules():
    fid = new_fabric()
    with pytest.raises(FabricError, match="what is changing"):
        revisions.create_revision(uid("Admin"), fid, 0, " ", date.today())
    with pytest.raises(FabricError, match="Revision date"):
        revisions.create_revision(uid("Admin"), fid, 0, "x", date(2025, 1, 1))
    with pytest.raises(FabricError, match="another engineer"):
        revisions.create_revision(uid("Other"), fid, 0, "x", date.today())
    assert len(revisions.list_revisions(fid)) == 1


def test_detail_screen_renders_tabs():
    from streamlit.testing.v1 import AppTest
    fid = new_fabric()
    revisions.create_revision(uid("Admin"), fid, 0, "Trial", date.today())
    app = AppTest.from_file("../app.py", default_timeout=60)
    app.session_state["user_id"] = uid("Admin")
    app.session_state["library"] = ("detail", fid)
    app.run()
    app.switch_page("pages/library.py").run()
    assert not app.exception
    assert [t.label for t in app.tabs] == ["Technical specification", "Revision history",
                                           "Compare revisions", "Buyer approval", "Testing"]
````

## tests/test_module_de.py

````python
"""Modules D and E."""
from datetime import date

import pytest

from tests.test_module_a import DATA, YARN, database, png, uid  # noqa: F401
from services import approvals, fabrics, revisions, testing
from services.fabrics import FabricError
from storage import files

TODAY = date.today()
TEST = {"test_type": "GSM", "unit": "g/m2", "result": 162, "min_req": 152, "max_req": 168,
        "test_date": TODAY}


def new_fabric():
    return fabrics.create_fabric(uid("R&D Engineer"), DATA, YARN)


def test_submission_locks_and_decision_rules():
    owner, boss, fid = uid("R&D Engineer"), uid("R&D Manager"), new_fabric()
    with pytest.raises(FabricError, match="your own"):
        approvals.submit(uid("Other"), fid, 0, "Lab sample", TODAY)
    approvals.submit(owner, fid, 0, "Lab sample", DATA["rev_date"])
    assert fabrics.get_fabric(fid)["is_locked"]
    with pytest.raises(FabricError, match="already pending"):
        approvals.submit(owner, fid, 0, "Lab sample", TODAY)
    row = approvals.list_submissions(fid)[0]
    with pytest.raises(FabricError, match="Manager or Admin"):
        approvals.decide(owner, row["id"], "Approved", TODAY)
    with pytest.raises(FabricError, match="comment"):
        approvals.decide(boss, row["id"], "Rejected", TODAY)
    approvals.decide(boss, row["id"], "Approved", TODAY)
    with pytest.raises(FabricError, match="already has"):
        approvals.decide(boss, row["id"], "Rejected", TODAY, "x")
    with pytest.raises(FabricError, match="pending"):
        approvals.remove(boss, row["id"])
    with pytest.raises(FabricError, match="Only an Admin"):
        approvals.reopen(boss, row["id"])
    done = approvals.list_submissions(fid)[0]
    assert done["Days"] == (TODAY - DATA["rev_date"]).days
    library = {r["id"]: r for r in fabrics.library_rows()}
    assert library[fid]["Approval"] == "Approved (Rev 0)"
    approvals.reopen(uid("Admin"), row["id"])
    approvals.remove(boss, row["id"])
    assert approvals.list_submissions(fid) == [] and fabrics.get_fabric(fid)["is_locked"]


def test_summary_figures():
    rows = [{"Status": "Approved", "Days": 4}, {"Status": "Rejected", "Days": 6},
            {"Status": "Approved", "Days": 5}, {"Status": "Pending", "Days": 9}]
    k = approvals.summary(rows)
    assert (k["approval_pct"], k["avg_days"], k["pending"], k["oldest_pending"]) == (66.7, 5.0, 1, 9)
    assert approvals.summary([])["approval_pct"] is None


def test_test_records_reports_and_locked_revision():
    owner, fid = uid("R&D Engineer"), new_fabric()
    approvals.submit(owner, fid, 0, "Lab sample", TODAY)
    testing.add_test(owner, fid, 0, TEST, b"%PDF-1.4 sample")   # allowed after lock
    testing.add_test(owner, fid, 0, TEST | {"result": 180})
    testing.add_test(owner, fid, 0, TEST | {"min_req": None, "max_req": None}, png())
    rows = testing.list_tests(fid)
    assert [r["Verdict"] for r in rows] == ["Pass", "Fail", "No requirement"]
    assert files.load(rows[0]["reports"][0][1]).startswith(b"%PDF")
    assert rows[2]["reports"][0][0].endswith(".jpg")
    testing.attach_report(owner, rows[1]["id"], b"%PDF-1.4 late")
    assert testing.list_tests(fid)[1]["reports"]
    with pytest.raises(FabricError):                             # spec is still protected
        revisions.save_specification(owner, fid, 0, {}, {"GSM": (160, 166)})


def test_test_validation_and_removal():
    owner, boss, fid = uid("R&D Engineer"), uid("R&D Manager"), new_fabric()
    for change, message in [({"result": None}, "result"), ({"unit": "psi"}, "Unit"),
                            ({"min_req": 170, "max_req": 150}, "higher"),
                            ({"test_date": date(2025, 1, 1)}, "Testing date")]:
        with pytest.raises(FabricError, match=message):
            testing.add_test(owner, fid, 0, TEST | change)
    with pytest.raises(FabricError, match="PDF, JPG or PNG"):
        testing.add_test(owner, fid, 0, TEST, b"MZ not a report")
    assert testing.list_tests(fid) == []
    testing.add_test(owner, fid, 0, TEST)
    tid = testing.list_tests(fid)[0]["id"]
    with pytest.raises(FabricError):
        testing.set_removed(owner, tid, True)
    testing.set_removed(boss, tid, True)
    assert testing.list_tests(fid) == []
    with pytest.raises(FabricError):
        testing.set_removed(boss, tid, False)
    testing.set_removed(uid("Admin"), tid, False)
    assert len(testing.list_tests(fid)) == 1


@pytest.mark.parametrize("page", ["pages/approvals.py", "pages/testing.py", "pages/library.py"])
def test_screens_render(page):
    from streamlit.testing.v1 import AppTest
    fid = new_fabric()
    approvals.submit(uid("Admin"), fid, 0, "Lab sample", TODAY)
    testing.add_test(uid("Admin"), fid, 0, TEST)
    app = AppTest.from_file("../app.py", default_timeout=60)
    app.session_state["user_id"] = uid("Admin")
    app.session_state["library"] = ("detail", fid)
    app.run()
    app.switch_page(page).run()
    assert not app.exception and not app.error


def test_search_screen_renders():
    from streamlit.testing.v1 import AppTest
    fid = new_fabric()
    new_fabric()
    app = AppTest.from_file("../app.py", default_timeout=60)
    app.session_state["user_id"] = uid("Admin")
    app.session_state["similar_to"] = fid
    app.run()
    app.switch_page("pages/search.py").run()
    assert not app.exception and not app.error
    assert any("found" in m.value for m in app.markdown)
````

## tests/test_module_g.py

````python
"""Module G. Pure matching rules need no database."""
from services import search

BASE = {"Buyer": "A", "Type": "Solid", "Construction": "Single Jersey", "Composition": "100% Cotton",
        "Yarn Count": "30/1 Ne", "Gauge": 24, "GSM": 160, "Approval": "Not submitted"}


def row(i, **change):
    return BASE | {"id": i, "Fabric ID": f"FDL-2026-{i:04d}"} | change


ROWS = [row(1),
        row(2, GSM=168, Approval="Approved (Rev 0)"),
        row(3, Construction="1x1 Rib", Composition="95% Cotton 5% Elastane",
            **{"Yarn Count": "30/1 Ne + 20 Denier"}, GSM=220, Buyer="B"),
        row(4, **{"Yarn Count": "130 Denier"}, GSM=169)]


def ids(found):
    return [r["id"] for r in found]


def test_criteria_search():
    assert ids(search.search(ROWS, fabric_id="0003")) == [3]
    assert ids(search.search(ROWS, buyers=["B"])) == [3]
    assert ids(search.search(ROWS, composition="elastane cotton")) == [3]
    assert ids(search.search(ROWS, count="30")) == [1, 2, 3]        # not 130
    assert ids(search.search(ROWS, count="30/1")) == [1, 2, 3]
    assert ids(search.search(ROWS, gsm_from=160, gsm_to=168)) == [1, 2]
    assert ids(search.search(ROWS, constructions=["single jersey"], approved_only=True)) == [2]


def test_composition_ignores_order_and_punctuation():
    key = search.composition_key
    assert key("95% Cotton 5% Elastane") == key("5% elastane, 95% cotton")
    assert key("95% Cotton 5% Elastane") != key("100% Cotton")


def test_similar_ranking_and_tolerance():
    found, total = search.similar(ROWS, ROWS[0], 5)
    assert total == 6 and ids(found)[0] == 2 and found[0]["Score"] == "6/6"   # 168 is within +5%
    four = next(r for r in found if r["id"] == 4)
    assert four["Score"] == "4/6" and "GSM" not in four["Matched"]            # 169 is outside
    assert 1 not in ids(found)                                                # never itself
    assert ids(search.similar(ROWS, ROWS[0], 5, min_points=6)[0]) == [2]


def test_blank_requirements_are_ignored():
    found, total = search.similar(ROWS, {"GSM": 220, "Type": None, "Composition": ""})
    assert total == 1 and ids(found) == [3]
    assert search.similar(ROWS, {}) == ([], 0)
````

## tests/test_module_h.py

````python
"""Module H."""
import io
from datetime import date, timedelta

import pytest
from openpyxl import load_workbook
from pypdf import PdfReader

from tests.test_module_a import DATA, YARN, database, uid  # noqa: F401
from services import approvals, fabrics, reports, testing
from services.fabrics import FabricError

TODAY = date.today()


@pytest.fixture(scope="module")
def sample(database):  # noqa: F811
    owner, boss = uid("R&D Engineer"), uid("R&D Manager")
    ids = []
    for buyer, when, name in [("Alpha", date(2026, 1, 10), "=HYPERLINK(1)"),
                              ("Alpha", date(2026, 1, 20), "Two <b>"),
                              ("Beta", date(2026, 3, 5), "Three")]:
        ids.append(fabrics.create_fabric(
            owner, DATA | {"buyer": buyer, "rev_date": when, "fabric_name": name}, YARN))
    for fid, status in zip(ids, ["Approved", "Rejected", None]):
        approvals.submit(owner, fid, 0, "Lab sample", TODAY - timedelta(4))
        if status:
            row = approvals.list_submissions(fid)[0]
            approvals.decide(boss, row["id"], status, TODAY - timedelta(1), "note")
    testing.add_test(owner, ids[0], 0, {"test_type": "GSM", "unit": "g/m2", "result": 200,
                                        "max_req": 168, "test_date": TODAY})
    return ids


def test_figures(sample):
    d = reports.build()
    k = dict(reports.kpis(d))
    assert (k["Developed fabrics"], k["Buyers"], k["Submissions"], k["Pending submissions"]) == (3, 2, 3, 1)
    assert k["Approval rate % (of decided)"] == 50.0 and k["Average days to decision"] == 3.0
    assert k["Oldest pending (days)"] == 4 and k["Failed tests"] == 1
    assert d["monthly"] == [{"Month": "2026-01", "Fabrics": 2}, {"Month": "2026-02", "Fabrics": 0},
                            {"Month": "2026-03", "Fabrics": 1}]
    alpha = d["buyers"][0]
    assert (alpha["Buyer"], alpha["Fabrics"], alpha["Approval %"]) == ("Alpha", 2, 50.0)


def test_filters(sample):
    d = reports.build(buyers=["Beta"])
    assert len(d["fabrics"]) == 1 and len(d["submissions"]) == 1 and d["tests"] == []
    assert len(reports.build(date_to=date(2026, 1, 31))["fabrics"]) == 2
    assert reports.month_counts([date(2025, 12, 1), date(2026, 1, 1)])[1]["Month"] == "2026-01"


def test_excel_and_pdf(sample):
    boss = uid("R&D Manager")
    d = reports.build()
    book = load_workbook(io.BytesIO(reports.excel_report(boss, d, "All")))
    assert book.sheetnames == ["Summary", "Fabrics", "Buyer-wise", "Monthly", "Submissions", "Tests"]
    sheet = book["Fabrics"]
    assert sheet.max_row == 4
    assert sheet["E2"].value == "=HYPERLINK(1)" and sheet["E2"].data_type == "s"
    for content in (reports.pdf_report(boss, d, "All"), reports.fabric_sheet(boss, sample[1])):
        text = "".join(p.extract_text() for p in PdfReader(io.BytesIO(content)).pages)
        assert "FDL-2026-" in text


def test_engineer_cannot_export(sample):
    engineer = uid("R&D Engineer")
    for call in (lambda: reports.excel_report(engineer, reports.build(), "x"),
                 lambda: reports.pdf_report(engineer, reports.build(), "x"),
                 lambda: reports.fabric_sheet(engineer, sample[0])):
        with pytest.raises(FabricError, match="Manager or Admin"):
            call()


@pytest.mark.parametrize("name,exports", [("Admin", True), ("R&D Engineer", False)])
def test_dashboard_screen(sample, name, exports):
    from streamlit.testing.v1 import AppTest
    app = AppTest.from_file("../app.py", default_timeout=60)
    app.session_state["user_id"] = uid(name)
    app.run()
    assert not app.exception and app.metric[0].value == "3"
    assert ("Export" in [s.value for s in app.subheader]) is exports
````

## tests/test_stage2.py

````python
"""Needs TEST_DATABASE_URL pointing to an EMPTY throwaway database. It is wiped."""
import os

import pytest

URL = os.getenv("TEST_DATABASE_URL")
if not URL:
    pytest.skip("TEST_DATABASE_URL not set", allow_module_level=True)
os.environ["DATABASE_URL"] = URL

from alembic import command  # noqa: E402
from alembic.config import Config  # noqa: E402
from sqlalchemy import select, text  # noqa: E402
from sqlalchemy.exc import DBAPIError, IntegrityError  # noqa: E402

from auth.permissions import can, can_edit_revision  # noqa: E402
from db import seed  # noqa: E402
from db.base import session_scope  # noqa: E402
from db.models import AuditLog, Fabric, FabricRevision, FabricYarn, User  # noqa: E402
from services import users  # noqa: E402
from services.fabrics import library_rows, next_fabric_code  # noqa: E402


@pytest.fixture(scope="module", autouse=True)
def database():
    config = Config("alembic.ini")
    command.downgrade(config, "base")
    command.upgrade(config, "head")
    seed.main()
    yield
    command.downgrade(config, "base")


def uid(email):
    with session_scope() as s:
        return s.scalar(select(User.id).where(User.email == email))


def test_sample_data_and_codes():
    assert len(library_rows()) == 6
    with session_scope() as s:
        assert next_fabric_code(s, 2026) == "FDL-2026-0007"
        assert next_fabric_code(s, 2027) == "FDL-2027-0001"


def test_yarn_percentages_total_100():
    with session_scope() as s:
        for rev in s.scalars(select(FabricRevision)):
            assert sum(y.percentage for y in rev.yarns) == 100


def test_duplicate_fabric_id_blocked():
    with pytest.raises(IntegrityError), session_scope() as s:
        old = s.scalar(select(Fabric))
        s.add(Fabric(fabric_code=old.fabric_code, buyer_id=old.buyer_id, buyer_holder="x",
                     fabric_name="x", fabric_type="Solid"))


@pytest.mark.parametrize("sql", [
    "UPDATE fabric_revisions SET gsm = 999 WHERE is_locked",
    "DELETE FROM fabric_revisions WHERE is_locked",
    "UPDATE fabric_yarns SET percentage = 1 WHERE revision_id IN "
    "(SELECT id FROM fabric_revisions WHERE is_locked)",
])
def test_locked_history_cannot_change(sql):
    with pytest.raises(DBAPIError, match="locked"), session_scope() as s:
        s.execute(text(sql))


def test_locked_revision_rejects_new_yarn():
    with pytest.raises(DBAPIError, match="locked"), session_scope() as s:
        rev = s.scalar(select(FabricRevision).where(FabricRevision.is_locked))
        s.add(FabricYarn(revision_id=rev.id, yarn_count="30/1", count_system="Ne",
                         fibre="x", percentage=1))


def test_role_rules():
    assert can("Admin", "restore") and not can("R&D Manager", "restore")
    assert not can("R&D Engineer", "export")
    assert can_edit_revision("R&D Engineer", 1, 1, False)
    assert not can_edit_revision("R&D Engineer", 1, 2, False)
    assert not can_edit_revision("Admin", 1, 1, True)


def test_user_management_and_audit():
    admin, engineer = uid("admin@demo.example"), uid("engineer@demo.example")
    with pytest.raises(users.UserError):
        users.create_user(engineer, "X", "x@demo.example", "Passw0rd!", "Admin")
    with pytest.raises(users.UserError, match="last active Admin"):
        users.update_user(admin, admin, "Admin", False)
    users.create_user(admin, "New", "NEW@demo.example", "Passw0rd!", "R&D Engineer")
    assert users.authenticate("new@demo.example", "Passw0rd!")
    users.update_user(admin, uid("new@demo.example"), "R&D Engineer", False)
    assert users.authenticate("new@demo.example", "Passw0rd!") is None
    with session_scope() as s:
        assert s.scalar(select(AuditLog).where(AuditLog.user_id == admin, AuditLog.action == "edit"))


def test_login_lockout():
    for _ in range(users.MAX_TRIES):
        assert users.authenticate("manager@demo.example", "wrong") is None
    with pytest.raises(users.UserError, match="Too many"):
        users.authenticate("manager@demo.example", "wrong")


def test_login_screen_logs_in():
    from streamlit.testing.v1 import AppTest
    users.create_user(uid("admin@demo.example"), "UI", "ui@demo.example", "Passw0rd!", "Admin")
    app = AppTest.from_file("../app.py", default_timeout=30).run()
    app.text_input[0].set_value("ui@demo.example")
    app.text_input[1].set_value("Passw0rd!")
    app.button[0].click().run()
    assert not app.exception
    assert any(t.value == "Dashboard" for t in app.title)
````

## validators/__init__.py

(empty file)

## validators/fabric.py

````python
"""Input rules. The limits only catch typing mistakes; they are not textile standards."""
from datetime import date
from decimal import Decimal

FABRIC_TYPES = ("Solid", "AOP", "YD")
COUNT_SYSTEMS = ("Ne", "Denier")
RANGES = {"gsm": ("GSM", 50, 800), "finished_width": ("Finished width (inch)", 5, 130),
          "machine_gauge": ("Machine gauge", 3, 60), "machine_dia": ("Machine dia (inch)", 3, 60),
          "stitch_length": ("Stitch length (mm)", 0.5, 20)}
REQUIRED_TEXT = {"buyer_holder": ("Buyer Holder", 100), "fabric_name": ("Fabric Name", 150),
                 "construction": ("Construction", 100), "composition": ("Composition", 200)}
REQUIRED_NUMBERS = ("gsm", "finished_width")


def _blank(value) -> bool:
    return value is None or value != value or str(value).strip() == ""   # value != value is NaN


def validate(data: dict, yarns: list[dict]) -> tuple[dict, list[dict], list[str]]:
    """Returns cleaned fabric data, cleaned yarn rows and a list of problems."""
    errors, clean = [], dict(data)
    for key, (label, limit) in REQUIRED_TEXT.items():
        clean[key] = " ".join(str(data.get(key) or "").split())
        if not clean[key]:
            errors.append(f"{label} is required.")
        elif len(clean[key]) > limit:
            errors.append(f"{label} is longer than {limit} characters.")
    if data.get("fabric_type") not in FABRIC_TYPES:
        errors.append("Select Fabric Type: Solid, AOP or YD.")
    for key, (label, low, high) in RANGES.items():
        value = data.get(key)
        if _blank(value):
            clean[key] = None
            if key in REQUIRED_NUMBERS:
                errors.append(f"{label} is required.")
        elif not low <= float(value) <= high:
            errors.append(f"{label} must be between {low} and {high}.")
    if not data.get("rev_date"):
        errors.append("Development Date is required.")
    elif data["rev_date"] > date.today():
        errors.append("Development Date cannot be in the future.")

    rows = []
    for row in yarns:
        if all(_blank(row.get(k)) for k in ("yarn_count", "fibre", "percentage")):
            continue
        if any(_blank(row.get(k)) for k in ("yarn_count", "count_system", "fibre", "percentage")):
            errors.append("Each yarn row needs count, count system, fibre and percentage.")
            break
        count, fibre = str(row["yarn_count"]).strip(), str(row["fibre"]).strip()
        share = Decimal(str(row["percentage"])).quantize(Decimal("0.01"))
        sl = None if _blank(row.get("stitch_length")) else Decimal(str(row["stitch_length"]))
        if row["count_system"] not in COUNT_SYSTEMS or len(count) > 30 or len(fibre) > 60:
            errors.append("Check count system, yarn count and fibre length in the yarn table.")
        elif not 0 < share <= 100 or (sl is not None and not 0.5 <= sl <= 20):
            errors.append("Check yarn percentage and yarn stitch length.")
        rows.append({"yarn_count": count, "count_system": row["count_system"], "fibre": fibre,
                     "percentage": share, "stitch_length": sl})
    if not rows:
        errors.append("Add at least one yarn row.")
    elif sum(r["percentage"] for r in rows) != 100:
        errors.append(f"Yarn percentages total {sum(r['percentage'] for r in rows)}; they must total 100.")
    return clean, rows, errors
````
