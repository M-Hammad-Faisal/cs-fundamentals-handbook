# Database Access: Exercises

These problems go with the [Database Access lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
from sqlalchemy import ForeignKey, String, create_engine, select, func
from sqlalchemy.pool import StaticPool
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, Session
from sqlalchemy import event
from sqlalchemy.orm import selectinload

class Base(DeclarativeBase):
    pass

class Author(Base):
    __tablename__ = "authors"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(80), unique=True)
    books: Mapped[list["Book"]] = relationship(back_populates="author", cascade="all, delete-orphan")

class Book(Base):
    __tablename__ = "books"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(120))
    year: Mapped[int | None]
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"))
    author: Mapped[Author] = relationship(back_populates="books")

engine = create_engine(
    "sqlite://",                                           # in production: "postgresql+psycopg://user:pw@host/db" (from an env var)
    connect_args={"check_same_thread": False},             # an in-memory SQLite database lives in ONE connection; these two lines
    poolclass=StaticPool,                                  # let every thread (such as a web server's) share that same connection
)
Base.metadata.create_all(engine)                           # create the tables (use migrations in real projects, see below)

with Session(engine) as session:
    herbert = Author(name="Frank Herbert", books=[Book(title="Dune", year=1965), Book(title="Dune Messiah", year=1969)])
    austen = Author(name="Jane Austen", books=[Book(title="Emma", year=1815)])
    orwell = Author(name="George Orwell", books=[Book(title="1984", year=1949)])
    session.add_all([herbert, austen, orwell])
    session.commit()                                       # one transaction: all rows or none

with Session(engine) as session:
    print(session.scalar(select(func.count()).select_from(Book)), "books")

# 4 books


class QueryCounter:
    def __init__(self, engine):
        self.count = 0
        event.listen(engine, "before_cursor_execute", self._hit)
    def _hit(self, *args):
        self.count += 1
    def reset(self):
        self.count = 0

counter = QueryCounter(engine)

with Session(engine) as session:
    counter.reset()
    authors = session.scalars(select(Author).order_by(Author.name)).all()       # 1 query for the authors
    summary = {a.name: len(a.books) for a in authors}                           # a.books triggers 1 query PER author
    print("lazy loading:", counter.count, "queries for", len(authors), "authors")

# lazy loading: 4 queries for 3 authors

with Session(engine) as session:
    counter.reset()
    authors = session.scalars(select(Author).options(selectinload(Author.books)).order_by(Author.name)).all()
    summary = {a.name: len(a.books) for a in authors}                           # books already loaded
    print("selectinload:", counter.count, "queries; result:", summary)

# selectinload: 2 queries; result: {'Frank Herbert': 2, 'George Orwell': 1, 'Jane Austen': 2}


class BookRepository:
    def __init__(self, session: Session):
        self.session = session

    def by_author(self, name: str) -> list[Book]:
        return list(self.session.scalars(select(Book).join(Author).where(Author.name == name).order_by(Book.year)))

    def add(self, author_name: str, title: str, year: int) -> Book:
        author = self.session.scalar(select(Author).where(Author.name == author_name)) or Author(name=author_name)
        book = Book(title=title, year=year, author=author)
        self.session.add(book)
        return book

with Session(engine) as session:
    repo = BookRepository(session)
    repo.add("Ursula K. Le Guin", "A Wizard of Earthsea", 1968)
    session.commit()
    print([b.title for b in repo.by_author("Ursula K. Le Guin")])

# ['A Wizard of Earthsea']
```

</details>

## Problems

1. Add a `Review` model (book, rating 1 to 5, text) with a relationship from `Book`. Write a query returning each book's average rating, ordered best first.
2. Write a function `titles_by_author(session)` returning `{author: [titles]}` in exactly **two** queries, and assert it with the `QueryCounter`.
3. Using `with_for_update`, sketch a `transfer(session, from_id, to_id, amount)` that cannot overdraw an account. Why do you lock accounts in a consistent order?
4. Convert `BookRepository.add` to raise a clear error if `year` is in the future.
5. What SQL does `select(Book).where(Book.year < 1950)` generate? (Print `str(statement)`.)
6. Explain why a session must not be shared between threads.

<details>
<summary>Solutions</summary>

1. ```python
   from sqlalchemy import Text
   class Review(Base):
       __tablename__ = "reviews"
       id: Mapped[int] = mapped_column(primary_key=True)
       book_id: Mapped[int] = mapped_column(ForeignKey("books.id"))
       rating: Mapped[int]
       text: Mapped[str] = mapped_column(Text, default="")
   Base.metadata.create_all(engine)
   with Session(engine) as s:
       dune = s.scalar(select(Book).where(Book.title == "Dune"))
       emma = s.scalar(select(Book).where(Book.title == "Emma"))
       s.add_all([Review(book_id=dune.id, rating=5), Review(book_id=dune.id, rating=4), Review(book_id=emma.id, rating=3)])
       s.commit()
       best = s.execute(select(Book.title, func.avg(Review.rating).label("avg")).join(Review, Review.book_id == Book.id)
                        .group_by(Book.id).order_by(func.avg(Review.rating).desc())).all()
       print(best)
   # [('Dune', 4.5), ('Emma', 3.0)]
   ```
2. ```python
   def titles_by_author(session):
       authors = session.scalars(select(Author).options(selectinload(Author.books)).order_by(Author.name)).all()
       return {a.name: sorted(b.title for b in a.books) for a in authors}
   with Session(engine) as s:
       counter.reset()
       result = titles_by_author(s)
       assert counter.count == 2, counter.count
       print(result["Frank Herbert"])
   # ['Dune', 'Dune Messiah']
   ```
3. ```python
   def transfer(session, from_id, to_id, amount):
       first, second = sorted([from_id, to_id])                  # consistent lock order avoids deadlocks between opposite transfers
       accounts = {a.id: a for a in session.scalars(select(Account).where(Account.id.in_([first, second])).order_by(Account.id).with_for_update())}
       if accounts[from_id].balance < amount:
           raise ValueError("insufficient funds")
       accounts[from_id].balance -= amount
       accounts[to_id].balance += amount
   ```
   (`Account` is a model with `id` and `balance`; SQLite ignores `FOR UPDATE`, PostgreSQL and MySQL honour it.) Two transfers in opposite directions would otherwise each hold one lock and wait for the other: a deadlock.
4. ```python
   import datetime
   def add_checked(self, author_name, title, year):
       if year > datetime.date.today().year:
           raise ValueError("year cannot be in the future")
       return self.add(author_name, title, year)
   BookRepository.add_checked = add_checked
   ```
5. ```python
   print(str(select(Book).where(Book.year < 1950)).replace("\n", " "))
   # SELECT books.id, books.title, books.year, books.author_id  FROM books  WHERE books.year < :year_1
   ```
   The value is a **bound parameter** (`:year_1`), not text in the SQL.
6. A session holds a connection and an identity map of loaded objects with no internal locking; two threads using it concurrently can corrupt that state or interleave statements on one connection. Create one session per thread or per request.

</details>

### Sessions in Depth

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from sqlalchemy import ForeignKey, create_engine, event, func, inspect, select, update
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, relationship
from sqlalchemy.orm.exc import DetachedInstanceError
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm.exc import StaleDataError
from sqlalchemy.orm import joinedload, raiseload, selectinload
from sqlalchemy.exc import InvalidRequestError
from sqlalchemy import insert
from sqlalchemy.dialects.sqlite import insert as sqlite_insert
import sqlite3
from sqlalchemy.exc import TimeoutError as PoolTimeout
from sqlalchemy.pool import QueuePool

class Base(DeclarativeBase):
    pass

class Team(Base):
    __tablename__ = "teams"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)
    players: Mapped[list["Player"]] = relationship(back_populates="team", order_by="Player.name")

class Player(Base):
    __tablename__ = "players"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)
    score: Mapped[int] = mapped_column(default=0)
    team_id: Mapped[int] = mapped_column(ForeignKey("teams.id"))
    team: Mapped[Team] = relationship(back_populates="players")

engine = create_engine("sqlite://", connect_args={"autocommit": False})   # standard transaction behaviour (Python 3.12+)
Base.metadata.create_all(engine)

with Session(engine) as s, s.begin():
    s.add_all([Team(name="red", players=[Player(name="ana", score=10), Player(name="bo", score=20)]),
               Team(name="blue", players=[Player(name="cy", score=30)])])

statements = []
@event.listens_for(engine, "before_cursor_execute")
def record(conn, cursor, statement, parameters, context, executemany):
    statements.append(statement.split()[0])

def state(obj):
    info = inspect(obj)
    return next(n for n in ("transient", "pending", "persistent", "detached", "deleted") if getattr(info, n))

with Session(engine) as s:
    red = s.scalar(select(Team).where(Team.name == "red"))
    dee = Player(name="dee", team_id=red.id)
    print(state(dee))
    s.add(dee)
    print(state(dee), dee.id)
    s.flush()                        # send the INSERT now, still inside the transaction
    print(state(dee), dee.id is not None)
    s.rollback()
    print(state(dee))
# transient
# pending None
# persistent True
# transient
# detached

with Session(engine) as s:
    a = s.scalar(select(Player).where(Player.name == "ana"))
    b = s.get(Player, a.id)
    print(a is b)
# True

with Session(engine) as s:
    ana = s.scalar(select(Player).where(Player.name == "ana"))
    ana.score += 1
    s.commit()                        # ana's attributes are now expired
try:
    ana.score
except DetachedInstanceError:
    print("expired and detached: cannot reload")
# expired and detached: cannot reload

with Session(engine, expire_on_commit=False) as s:
    ana = s.scalar(select(Player).where(Player.name == "ana"))
    s.commit()
# ana 11

skipped = []
with Session(engine) as s, s.begin():
    blue = s.scalar(select(Team).where(Team.name == "blue"))
    for name in ["eve", "ana", "fay"]:          # "ana" already exists
        try:
            with s.begin_nested():
                s.add(Player(name=name, team_id=blue.id))
        except IntegrityError:
            skipped.append(name)

with Session(engine) as s:
    print(skipped, s.scalars(select(Player.name).order_by(Player.name)).all())
# ['ana'] ['ana', 'bo', 'cy', 'eve', 'fay']

def score_of(name):
    with Session(engine) as s:
        return s.scalar(select(Player.score).where(Player.name == name))

s1, s2 = Session(engine), Session(engine)
p1 = s1.scalar(select(Player).where(Player.name == "ana")); v1 = p1.score; s1.commit()
p2 = s2.scalar(select(Player).where(Player.name == "ana")); v2 = p2.score; s2.commit()
p1.score = v1 + 5; s1.commit()          # written from a value read earlier
p2.score = v2 + 5; s2.commit()          # overwrites the first change
s1.close(); s2.close()
# 16

for _ in range(2):
    with Session(engine) as s, s.begin():
        s.execute(update(Player).where(Player.name == "ana").values(score=Player.score + 5))
# 26

def spend(name, cost):
    with Session(engine) as s, s.begin():
        result = s.execute(update(Player).where(Player.name == name, Player.score >= cost)
                           .values(score=Player.score - cost))
        return result.rowcount == 1

# True False 6

class Doc(Base):
    __tablename__ = "docs"
    id: Mapped[int] = mapped_column(primary_key=True)
    body: Mapped[str]
    version: Mapped[int] = mapped_column(nullable=False)
    __mapper_args__ = {"version_id_col": version}

Base.metadata.create_all(engine)
with Session(engine) as s, s.begin():
    s.add(Doc(id=1, body="draft"))

first, second = Session(engine, expire_on_commit=False), Session(engine, expire_on_commit=False)
d1 = first.get(Doc, 1); first.commit()
d2 = second.get(Doc, 1); second.commit()
d1.body = "edit by ana"; first.commit()
d2.body = "edit by bo"
try:
    second.commit()
except StaleDataError:
    second.rollback()
    print("conflict: reload and retry")
first.close(); second.close()
# conflict: reload and retry
# 2

for label, option in [("selectin", selectinload(Team.players)), ("joined", joinedload(Team.players))]:
    with Session(engine) as s:
        statements.clear()
        teams = s.scalars(select(Team).options(option).order_by(Team.name)).unique().all()
        print(label, len(statements), [(t.name, len(t.players)) for t in teams])
# selectin 2 [('blue', 3), ('red', 2)]
# joined 1 [('blue', 3), ('red', 2)]

with Session(engine) as s:
    team = s.scalars(select(Team).options(raiseload(Team.players))).first()
    try:
        team.players
    except InvalidRequestError:
        print("lazy load blocked")
# lazy load blocked

with Session(engine) as s, s.begin():
    red_id = s.scalar(select(Team.id).where(Team.name == "red"))
    statements.clear()
    s.execute(insert(Player), [{"name": f"p{i:03}", "score": i, "team_id": red_id} for i in range(100)])
    print(statements)
# ['INSERT']

stmt = sqlite_insert(Player).values([{"name": "ana", "score": 100, "team_id": red_id},
                                     {"name": "gus", "score": 7, "team_id": red_id}])
stmt = stmt.on_conflict_do_update(index_elements=[Player.name], set_={"score": stmt.excluded.score})
with Session(engine) as s, s.begin():
    s.execute(stmt)
# 100 7

def page_after(s, last_id, size):
    return s.execute(select(Player.id, Player.name).where(Player.id > last_id).order_by(Player.id).limit(size)).all()

with Session(engine) as s:
    last, pages, seen = 0, 0, 0
    while rows := page_after(s, last, 40):
        last, pages, seen = rows[-1].id, pages + 1, seen + len(rows)
    print(pages, seen, s.scalar(select(func.count()).select_from(Player)))
# 3 106 106

MIGRATIONS = [
    "CREATE TABLE users (id INTEGER PRIMARY KEY, fullname TEXT NOT NULL)",
    "ALTER TABLE users ADD COLUMN display_name TEXT",                                  # expand
    "UPDATE users SET display_name = fullname WHERE display_name IS NULL",             # backfill
]

def migrate(conn):
    done = conn.execute("PRAGMA user_version").fetchone()[0]
    for number, sql in enumerate(MIGRATIONS[done:], start=done + 1):
        with conn:                                   # commit, or roll back on error
            conn.execute("BEGIN")
            conn.execute(sql)
            conn.execute(f"PRAGMA user_version = {number}")   # our own integer, never user input
    return done, conn.execute("PRAGMA user_version").fetchone()[0]

db = sqlite3.connect(":memory:", isolation_level=None)
# (0, 3)
# (3, 3)
db.close()

small = create_engine("sqlite://", poolclass=QueuePool, pool_size=1, max_overflow=0, pool_timeout=0.1)
held = small.connect()
try:
    small.connect()
except PoolTimeout:
    print("pool exhausted")
held.close()
with small.connect():
    print("available again")
# pool exhausted
# available again
```

</details>

1. What state is an object in after `session.delete(obj)` and `flush`, before commit?
2. Write `rename(player_id, new_name)` that returns `False` instead of raising if the name is taken.
3. Write one `UPDATE` that adds 1 to every player in team `blue`, and print how many rows changed.
4. Use a single query to return each team's name and total score, highest first.
5. Why does `commit` expire objects, and when would you turn that off?
6. You must make `users.email` required and unique on a live system with some empty rows. Give the migration steps.

<details>
<summary>Solutions</summary>

1. ```python
   with Session(engine) as s:
       gus = s.scalar(select(Player).where(Player.name == "gus"))
       s.delete(gus)
       s.flush()
       print(state(gus))
       s.rollback()
       print(state(gus))
   # deleted
   # persistent
   ```
2. ```python
   def rename(player_id, new_name):
       try:
           with Session(engine) as s, s.begin():
               s.get(Player, player_id).name = new_name
           return True
       except IntegrityError:
           return False
   with Session(engine) as s:
       ids = dict(s.execute(select(Player.name, Player.id).where(Player.name.in_(["bo", "cy"]))).all())
   print(rename(ids["bo"], "cy"), rename(ids["bo"], "bob"))
   # False True
   ```
3. ```python
   with Session(engine) as s, s.begin():
       blue_ids = select(Team.id).where(Team.name == "blue")
       print(s.execute(update(Player).where(Player.team_id.in_(blue_ids)).values(score=Player.score + 1)).rowcount)
   # 3
   ```
4. ```python
   with Session(engine) as s:
       total = func.sum(Player.score)
       print(s.execute(select(Team.name, total).join(Team.players).group_by(Team.id).order_by(total.desc())).all())
   # [('red', 5077), ('blue', 33)]
   ```
5. So that later reads see what is in the database now, including changes by others and server defaults. Turn it off when you only need to read the values after commit (for example to build a response) and staleness is acceptable.
6. Deploy code that always writes an email; backfill or clean the empty and duplicate rows; create the unique index (using the database's non-blocking option if it has one); then add the `NOT NULL` rule. Each step is a separate migration.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Database Access from Python](01-sqlalchemy-and-database-access.md) · [Sessions in Depth](02-object-states-concurrency-and-migrations.md)
