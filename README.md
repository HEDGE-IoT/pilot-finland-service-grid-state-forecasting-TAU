# Pilot Finland – Grid State Forecasting

## General Information and Purpose

**Service Name/Title**: Grid State Forecasting  
**Description and Purpose**: Short-term forecasts (day-ahead) of state variables (voltages, currents) of the grid.  
**Owner/Contact Information**: TAU  

---

## Functional Requirements

- The system should be able to receive and use load and generation forecast values as well as data concerning grid topology and characteristics.  
- Perform a predictive power flow analysis.  
- Provide grid’s state forecast for the day ahead with one-hour resolution.  
- The system should be able to publish the forecast results to the message broker.  
- The system should be able to receive necessary data from the message broker.  

---

## Non-Functional Requirements

- Forecasts (load and generation) should be available and updated (every hour).  
- Grid topology and characteristics should be available.  
- 99.9% uptime for the service.  

---

## Service Interfaces

- **Visualization**: Grafana (or similar) will be used to visualize predictions or forecasts.  
- Grafana provides a pre-made HTTP API, so no additional interfaces need to be implemented.  

---

## Data Model

- Entities and relationships (to be defined).  
- Database schema (to be defined).  

---

## Integration and Dependencies

- External dependencies.  
- System dependencies.  
- Third-party integrations.  
- HEDGE-IoT Edge Devices/interfaces and cloud services integration.  
- Integration with the App Store.  
- Integration with the data space.  

---

## Security and Privacy

- **Data Sensitivity**: Sensitive energy grid data must be protected.  
- **Access Control**: Role-based access mechanisms must be applied.  
- **Audit Logs**: Maintain logs for all access and operations.  

---

## Performance Considerations

- Stress testing should be conducted.  
- Response times must be optimized.  

---

## Deployment and Environment

- Configuration requirements.  
- CI/CD pipeline setup.  
- Monitoring and logging.  

---

## Testing and Validation

- Defined test cases.  
- Use of automated testing tools.  
- Acceptance tests.  
