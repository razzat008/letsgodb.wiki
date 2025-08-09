# Getting Started

## Prerequisites

- Go >= 1.20
- Linux, macOS, or Windows

## Setup

```sh
git clone https://github.com/razzat008/letsgodb.git
cd letsgodb
go build -o letsgodb main.go
```

## Running

```sh
./letsgodb
```

## Sample Queries

```sql
CREATE TABLE students (id INT, name TEXT, age INT);
INSERT INTO students VALUES (1, 'Apekshya', 19);
SELECT name FROM students WHERE age > 18;
```
---