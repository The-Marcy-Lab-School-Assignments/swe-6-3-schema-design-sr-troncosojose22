# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**

The genres column stores multiple comma-separated values instead of **atomic** ones, which you fix by creating a `genres` table and a `book_genres` junction table. It also violates that because `patron_name`, `patron_email`, `book_title`, and `author_name` only depend on `patron_id` and `book_id` respectively rather than the full row, causing duplicated data across checkouts, which you fix by extracting patrons and books into their own tables and referencing them via **foreign keys**. The final **schema** is six tables: `patrons`, `authors`, `books`, `genres`, `book_genres`, and `checkouts`, where `checkouts` stores only the foreign keys for who checked out what, and everything else is looked up via **joins**.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

A **one-to-many** relationship means one **record** in a **table** relates to multiple records in another, like one author writing many books, and is represented in a **relational database** by placing a **foreign key** on the "many" side (a books table with an author_id column). A **many-to-many** relationship means records on both sides can relate to multiple records on the other, like students enrolling in many courses and courses having many students, and cannot be represented with a single foreign key, so instead you create an association table (like enrollments) that holds foreign keys to both sides, turning the many-to-many into two one-to-many relationships.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

**Referential integrity** is the guarantee that a **foreign key** always points to a **row** that actually exists in the referenced **table**, so you can never have a `song` referencing an `artist_id` that doesn't exist. **PostgreSQL** enforces this by rejecting **inserts**, **updates**, or **deletes** that would create or leave behind an orphaned foreign key. This is why order matters: when creating tables, the referenced table must exist first (you can't create songs before artists if songs references a foreign key from artists), and when dropping tables, the order reverses, you must drop the referencing table first, otherwise PostgreSQL will throw an error because dropping artists would orphan rows in songs and violate the integrity it enforces.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

Without `UNIQUE (playlist_id, song_id)` on a `playlists_songs` **table** for example, the same song could be added to the same playlist multiple times, creating duplicate **rows** that are logically meaningless. Making each column individually `UNIQUE` would be far too strict and wouldn't solve the problem, it would mean each playlist could only ever contain one song, and each song could only ever belong to one playlist, which defeats the entire purpose of a **many-to-many** relationship. The composite constraint is the right fix because it enforces uniqueness on the combination, allowing a song to appear in many playlists and a playlist to contain many songs, while still preventing the exact same pair from being inserted twice.

---
