# Data Architecture

## Taken from Table 2.1 of Deciphering Data Architecture

| Characteristic              | Relational<br/>data<br/>warehouse | Data lake      | Modern data warehouse                  | Data fabric                        | Data lakehouse | Data mesh       |
|-----------------------------|-----------------------------------|----------------|----------------------------------------|------------------------------------|----------------|-----------------|
| Year introduced             | 1984                              | 2010           | 2011                                   | 2016                               | 2020           | 2019            |
| Centralized / decentralized | Centralized                       | Centralized    | Centralized                            | Centrailized                       | Centralized    | Decentralized   |
| Storage type                | Relational                        | Object         | Relational and Object                  | Relational and Object              | Object         | Domain-specific |
| Schema type                 | Schema-on-write                   | Schema-on-read | Schema-on-read and<br/>Schema-on-write | Schema-on-read and schema-on-write | Schema-on-read | Domain-specific |
| Data security               | High                              | Low to medium  | Medium to high                         | High                               | Medium         | Domain-specific |
| Data latency                | Low                               | High           | Low to high                            | Low to high                        | Medium to high | Domain-specific |
| Time to value               | Medium                            | Low            | Low                                    | Low                                | Low            | High            |
| Total cost of solution      | High                              | Low            | Medium                                 | Medium to high                     | Low to medium  | High            |
| Supported use cases         | Low                               | Low to medium  | Medium                                 | Medium to high                     | High           | High            |
| Difficulty of development   | Low                               | Medium         | Medium                                 | Medium                             | Medium to high | High            |
| Maturity of technology      | High                              | Medium         | Medium to high                         | Medium to high                     | Medium to high | Low             |
| Company skill set needed    | Low                               | Low to medium  | Medium                                 | Medium to high                     | Medium to high | High            |