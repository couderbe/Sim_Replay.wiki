## flow architecture of the app

![image](https://github.com/couderbe/Sim_Replay/assets/70839782/3dc4b7e8-2475-4133-8a28-e788ab165dca)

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