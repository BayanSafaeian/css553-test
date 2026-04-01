# CSS 553 Test
```mermaid
graph TB
subgraph Client
UI[User Interface]
GameLoop[Game Loop]
end
subgraph Server
API[API Gateway]
Match[Match Service]
LB[(Leaderboard DB)]
end
UI -->|user input| GameLoop
GameLoop -->|game state| API
API --> Match
Match --> LB
```