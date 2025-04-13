# Test Documentation

## Testing Scope
- **Integration Testing**: 
  - API Gateway ↔ Microservices communication
  - API Gateway ↔ MOM (Redis) interaction
- **Functional Testing**:
  - Request processing workflows
  - Failover mechanisms
  - Task management operations

## Prerequisites

### System Requirements
- Python 3.8+
- Redis server running locally (port 6379)
- MOM server running locally (port 50051)
- API gateway running
- All microservices available (or mocked)

## Tests execution
From project root (mom-grpc-microservices/)
```bash
cd api_gateway
```
```bash
pip install -r requirements.txt
```
```bash
python -m pytest tests/test_api_gateway.py -v
```


## Implemented Tests

### 1. Test: Request Processing (`test_request_processing`)
- **Purpose**: Verifies correct routing to microservices
- **Success Criteria**:
  - HTTP status code 200
  - `processed_immediately` = True
  - Response contains correct sum (15.0)
- **Execution**:
  ```bash
  pytest tests/test_api_gateway.py::test_request_processing -v
### 2. Test: MOM Failover (test_failover_to_mom)
- **Purpose**: Validates queueing mechanism when microservice fails
- **Success Criteria**:
  - HTTP status code 200
  - "queued" status in response
  - Presence of task_id
- **Execution**:
  ```bash
  pytest tests/test_api_gateway.py::test_failover_to_mom -v
  ```
### 3. Test: Task Retrieval (test_task_retrieval)
- **Purpose**: Verifies task status query functionality
- **Success Criteria**:
  - HTTP status code 200
  - Response contains valid status
- **Execution**:
  ```bash
  pytest tests/test_api_gateway.py::test_task_retrieval -v

## Test Cases Results
![image](https://github.com/user-attachments/assets/3372cf51-9738-405a-a9d0-53e9d3a7ac75)

| Test Case | Status | Description |
|-----------|--------|-------------|
| `test_request_processing` | :white_check_mark: PASSED | Validates successful request processing |
| `test_failover_to_mom` | :white_check_mark: PASSED | Verifies MOM failover mechanism |
| `test_task_retrieval` | :white_check_mark: PASSED | Tests task status retrieval functionality |

**Total Execution Time**: 5.51 seconds