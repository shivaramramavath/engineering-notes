# Presence and Typing Indicators

- Ephemeral state belongs **only in Redis** with short TTLs (`SET presence:<userId> online EX 45`), refreshed by client heartbeats every 15–20s—never write online/typing status to PostgreSQL!
