# Troubleshooting

Although ClassDB is designed to be easy to use and cause minimal issues, some problems or concerns could occur during use. This page describes these issues and potential solutions.

## Connection issues
| Cause | Solution |
|---|---|
| Username is not correct | Ensure the user name is correct and that the user has been created. Keep in mind that user names are case-sensitive. See the [Adding Users](Adding-Users) page and [Postgres' documentation](https://www.postgresql.org/docs/current/static/sql-syntax-lexical.html#SQL-SYNTAX-CONSTANTS) for more information on identifier quoting and folding. |
| Password is not correct | Use the correct password. If the password has been forgotten, it can [be reset](Changing-Passwords#resetting-a-forgotten-password) by an Instructor or DBManager. |
| Connection information is not correct or the server is refusing connections. | Ensure the server, port, and database information is correct and that it is being given to the client in the proper format. Also ensure that the PostgreSQL instance is running and has been configured to accept connections from the user's computer. |
| User is a Student and has too many connections open | [Close stray connections](Managing-User-Connections#killing-user-connections). If this becomes a recurring problem, consider [raising the Connection Limit](Student-Limitations#number-of-connections) and/or using a different client. |

## 