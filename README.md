# MyLearning

My study notes and practice code: SQL, PL/SQL, Python and coding-platform solutions. Most notes are Jupyter
notebooks, written while following a course, with my own examples and outputs.

## What is inside

| Folder | What it holds |
|---|---|
| [`SQL/SQL by Barra/My Notes`](SQL/SQL%20by%20Barra/My%20Notes) | SQL from basics to advanced on MySQL, one notebook per topic (list below) |
| [`SQL/PL SQL/PL SQL By Prashant`](SQL/PL%20SQL/PL%20SQL%20By%20Prashant) | PL/SQL (Oracle): topic list and introduction in `My Notes`, and Oracle's sample schemas in `Sample Data` |
| [`Python/Python By Barra/My Notes`](Python/Python%20By%20Barra/My%20Notes) | Python basics, one notebook per topic (list below) |
| [`Python/Scripts`](Python/Scripts) | Small standalone scripts (`hello.py` checks the Python setup) |
| [`Coding`](Coding) | Solutions from coding platforms, sorted by language, platform and difficulty |

### SQL notes (MySQL)

| Notebook | Topic |
|---|---|
| `00-DB-1. MyDatabase`, `00-DB-2.salesdb` | The practice databases and the connection |
| `01. B - Basic and Data Query` | SELECT, FROM, WHERE, ORDER BY, GROUP BY, HAVING, DISTINCT, LIMIT |
| `02. B - DDL`, `03. B - DML` | CREATE, ALTER, DROP; INSERT, UPDATE, DELETE |
| `04. I - Filtering Data` | Comparison, logical, BETWEEN, IN, LIKE |
| `05.1. I - Combining Data - JOINS`, `05.2. … SET Operators` | Basic and advanced joins, multi-table joins; UNION, UNION ALL, INTERSECT, EXCEPT |
| `06. I - Row-Level Functions` | String, numeric, date and time, and NULL functions; CASE |
| `07. I - Aggregation and Analytical Functions` | Aggregates; window aggregates, running and rolling totals, ranking functions |
| `08.1` to `08.4. A - Advanced SQL Techniques` | Subqueries and CTEs; views; CTAS and temporary tables; stored procedures and triggers |
| `09. A - Performance Optimization` | Indexes, partitions and performance tips |
| `101. sql_practice` | Practice queries |

B = basic, I = intermediate, A = advanced.

### Python notes

`01. Introduction`, `02. Working With Strings`, `03. Working With Numbers`, `04. Logic and Operators`,
`05. Conditional Statements`, `06. Loops`, `07. Data Structures`.

### Coding solutions

```
Coding/
└── sql/
    └── hackerrank/
        └── medium/
            └── revising-the-select-query/   README.md (the problem) + solution.sql
```

New solutions are added by the PushMyCode sync. The workflow `.github/workflows/auto_organize.yml` sorts anything
pushed to `Coding/incoming/` on the `TEST` branch into `Coding/<language>/<platform>/<difficulty>/<problem>/`.

## Run the notebooks

1. Python 3 with Jupyter (VS Code or JupyterLab).
2. For the SQL notes: a MySQL database and a SQL kernel or extension in the notebook. Keep the connection details
   (host, user, password) in your own environment, never in a notebook.
3. For PL/SQL: an Oracle database; the sample schemas in `Sample Data` come with their own install scripts and
   `README.md`.

## Credits

- Course notes follow the courses named in the folder names; the explanations and examples in the notebooks are
  my own notes.
- `SQL/PL SQL/PL SQL By Prashant/Sample Data/db-sample-schemas-23.3` are Oracle's sample schemas, © Oracle and/or
  its affiliates, under the licence in that folder (`LICENSE.txt`).
