## flow architecture of the app

![image](https://github.com/couderbe/Sim_Replay/assets/70839782/49a87d4e-ecf3-4719-baf4-c7b1056bedcc)

### training and import flow for flight model (WIP)

![image](https://github.com/couderbe/Sim_Replay/assets/70839782/c800ea91-8e29-4d16-b034-1cea20d35e57)

### override of MSFS flight model flow (WIP)

![image](https://github.com/couderbe/Sim_Replay/assets/70839782/328c6fc9-7e3e-4678-a105-1db8f2206805)


## Threads interactions during a record

```mermaid

sequenceDiagram
    participant UI as UI_thread
    participant SC as SimConnect_thread
    participant R as Recorder_thread
    UI->>SC: open_connection
    activate SC
    SC->>SC: refresh_FS2020_variables
    UI->>R:start_recording
    activate R
    loop 
        R->>SC: pick_values
        activate SC
        SC->>R: return_values
        deactivate SC
        R->>UI: send_signal
    end
    UI->>R: stop_recording
    deactivate R
    UI->>SC: close_connection
    deactivate SC

```