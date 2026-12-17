# NusaPerpus Library REST API

**Mubarak Atheeb · NIM 20250040223**

An Express 5 API for books, members, and loans. It follows the attached *Prisma with Express.js: a simple guide* by using Prisma 6, a shared Prisma client, Zod validation, and separate routes, controllers, and services. The project uses SQLite so the database runs from a local file.

## Run locally

Use Node.js 22 LTS or newer. Open a terminal in the extracted project folder.

```powershell
Copy-Item .env.example .env
npm ci
npm run db:generate
npm run db:migrate
npm start
```

On macOS or Linux, use `cp .env.example .env` for the first command. The API listens on `http://127.0.0.1:3000` and the supplied migration creates `prisma/dev.db`.

## Endpoints

| Resource | GET collection | GET one | POST | PUT |
| --- | --- | --- | --- | --- |
| Books | `/api/books` | `/api/books/:id` | `/api/books` | `/api/books/:id` |
| Members | `/api/members` | `/api/members/:id` | `/api/members` | `/api/members/:id` |
| Loans | `/api/loans` | `/api/loans/:id` | `/api/loans` | `/api/loans/:id` |

- Collection responses return `data` and `meta` with pagination details. Use `?page=1&size=10` on any collection and `?q=Pelangi` to search book titles.
- Book POST requires a 13-digit ISBN, title, and author. Stock defaults to 1. Book PUT requires all four fields and sets the available stock to the supplied value.
- Member POST and PUT both require a name and a unique email address.
- Loan POST requires existing book and member IDs. It decreases available stock and creates the loan in one transaction.
- Loan PUT takes the return timestamp, which is the loan's only editable field. A return restores one copy. Repeating the same return timestamp gives the same response without restoring an extra copy.
- GET and PUT return `200`. POST returns `201` with the new record and a `Location` header. Invalid inputs return `400`, missing records return `404`, and conflicts such as duplicate ISBNs or unavailable stock return `409`.

## Demonstrate the three resources

Paste this into a second PowerShell terminal with the server running. The script reads IDs from each response and uses a distinct ISBN and email on each run.

```powershell
$api = 'http://127.0.0.1:3000/api'
$headers = @{ 'Content-Type' = 'application/json' }
$tag = [DateTimeOffset]::UtcNow.ToUnixTimeMilliseconds()

$book = Invoke-RestMethod "$api/books" -Method Post -Headers $headers -Body (@{
  isbn = "$tag"; title = 'Laskar Pelangi'; author = 'Andrea Hirata'
} | ConvertTo-Json)
Invoke-RestMethod "$api/books/$($book.id)" -Method Put -Headers $headers -Body (@{
  isbn = $book.isbn; title = $book.title; author = $book.author; stock = 2
} | ConvertTo-Json)
Invoke-RestMethod "$api/books?q=Pelangi"
Invoke-RestMethod "$api/books/$($book.id)"

$member = Invoke-RestMethod "$api/members" -Method Post -Headers $headers -Body (@{
  name = 'Siti'; email = "siti.$tag@example.com"
} | ConvertTo-Json)
Invoke-RestMethod "$api/members/$($member.id)" -Method Put -Headers $headers -Body (@{
  name = 'Siti Rahma'; email = $member.email
} | ConvertTo-Json)
Invoke-RestMethod "$api/members"
Invoke-RestMethod "$api/members/$($member.id)"

$loan = Invoke-RestMethod "$api/loans" -Method Post -Headers $headers -Body (@{
  bookId = $book.id; memberId = $member.id
} | ConvertTo-Json)
Invoke-RestMethod "$api/loans"
Invoke-RestMethod "$api/loans/$($loan.id)"
Invoke-RestMethod "$api/loans/$($loan.id)" -Method Put -Headers $headers -Body (@{
  returnedAt = [DateTime]::UtcNow.ToString('o')
} | ConvertTo-Json)
Invoke-RestMethod "$api/books/$($book.id)"
```

The final book response has `stock: 2` because the loan was returned.

## References

- [Prisma and Express](https://www.prisma.io/express)
- [Zod documentation](https://zod.dev/)
- [Mangcoding Express and Prisma example](https://github.com/mangcoding/express-with-prisma)
