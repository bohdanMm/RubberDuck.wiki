# Overview
This page contains all non-functional requirements of this project. These requirements describe what the system is supposed to be, different properties of the system. They also concentrate on the user's expectations, so it is good to have them, although these requirements are non-mandatory.

## Performance

| #        | Non-Functional Requirement Description                                                                                                                                                                                 |
| -------- | --------                                                                                                                                                                                                               |
| 1        | The application shall load and be usable within 1 second.                                                                                                                                                              |
| 2        | The system shall be able to support 1000 simultaneous users.                                                                                                                                                           |
| 3        | Response time for queries and updates shall be not over 100 ms for simple endpoints (e.g. displaying user information, adding dishes/ingredients) and not over 200 ms for complex endpoints (e.g. ration calculation). |

## Reliability

| #        | Non-Functional Requirement Description                                                                                         |
| -------- | --------                                                                                                                       |
| 1        | The system shall be operational even if errors have occurred.                                                                  |
| 2        | The system shall have at least 80% uptime.                                                                                     |
| 3        | Downtime after a critical failure shall not exceed 5 hours. The average period of the downtime shall be between 2 and 5 hours. |

## Usability

| #        | Non-Functional Requirement Description                                                                                   |
| -------- | --------                                                                                                                 |
| 1        | The user shall see all their changes or changes made by the administrator dynamically.                                   |
| 2        | The interface shall be easy to master without additional hints and allow users to accomplish their goals without errors. |

## Supportability

| #        | Non-Functional Requirement Description                                                                                  |
| -------- | --------                                                                                                                |
| 1        | The system shall be available and usable in Google Chrome, Microsoft Edge, Opera, Mozilla Firefox, and Safari browsers. |

## Maintainability

| #        | Non-Functional Requirement Description                                                                                               |
| -------- | --------                                                                                                                             |
| 1        | The system shall be easy for testing.                                                                                                |
| 2        | The application shall make use of continuous integration in order to deploy features and bug fixes rapidly without facing downtimes. |

## Security

| #        | Non-Functional Requirement Description                                                                                        |
| -------- | --------                                                                                                                      |
| 1        | Only authorized users are allowed to make changes in the application.                                                         |
| 2        | Users’ passwords shall have the following restrictions: minimal length; minimal number of digits and letters in the password. |
| 3        | User access permissions for application may only be changed by the Administrator of the system.                               |
| 4        | All external communications between the server and clients must be encrypted.                                                 |

