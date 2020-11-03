# HTTP API list
## Stocks
- `GET` `/v1/stocks/search/q={query}` 종목 코드 검색
## User
- `POST` `/v1/users` User join
- `POST` `/v1/users/auth` User login
- `DELETE` `/v1/users/{id}/auth` User logout
- `GET` `/v1/users/{id}/auth-refresh` Auth token refresh
- `GET` `/v1/users/{id}` Return user info
- `DELETE` `/v1/users/{id}` Delete user
### Transactions
- `GET` `/v1/users/{user-id}/transactions` Return user's transaction list
- `POST` `/v1/users/transactions` Create new transaction (buy or sell)
- `PUT` `/v1/users/transactions/{id}` Update transaction
- `DELETE` `/v1/users/transactions/{id}` Delete transaction