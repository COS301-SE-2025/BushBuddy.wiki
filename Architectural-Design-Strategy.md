## Architectural Quality Requirements

| #   | Requirement   | Why it matters?                                                                   | Expected Quantities             |
| --- | ------------- | --------------------------------------------------------------------------------- | ------------------------------- |
| 1   | Reliability   | Animals need to be correctly identified by the AI as often as possible            | 99.5% accuracy                  |
| 2   | Security      | Protect user data, protect endangered animals,                                    | roll-based access control       |
| 3   | Performance   | Allow user to get result as quick as possible, allow for sufficient amount of QPS | ≥ 200 QPS                       |
| 4   | Scalability   | Handle burst seasons such as holiday seasons (December, and summer in general)    | 25 requests per second          |
| 5   | Availability  | Detection should be available anywhere, Users should experience minimal downtime  | on-device detection, 99% uptime |
| 6   | Extensibility | Allow for new features and animals to be added easily                             | N/A                             |

## Architectural Strategies (Still To Be Reviewed and Adjusted)

| Requirement   | Architectural Strategies        |
| ------------- | ------------------------------- |
| Reliability   | Layered                         |
| Security      | TLS & tokens                    |
| Performance   | On-device inference (togglable) |
| Scalability   | Horizontal Scale-out            |
| Availability  | Replication                     |

## Architectural Design and Patterns (Still To Be Reviewed and Adjusted)

| App Domains   | Architectural Pattern           |
| ------------- | ------------------------------- |
| Frontend      | MVC                             |
| AI            | Event Driven and (strategy for toggle)|
| Backend       | Micro services                  |
| API           | API Gateway                     |

## Architectural Constraints (TBD)