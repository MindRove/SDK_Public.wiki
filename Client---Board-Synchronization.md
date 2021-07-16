# Client - Board Synchronization 

Currently, only the MINDROVE_WIFI_BOARD supports this feature!
#### Two types of *sync* signals can be sent: **1** and **2**. 

## SEND SYNC
Example code in C++ :
```c#
char sync_signal = 1; // or 2 
board_shim.config_board(&sync_signal);
```
## RECEIVE SYNC

When a sync signal is sent, the board will return the sent value. 

*The sync signal is present in the other_channels with index{0} of 2.*

Example code in C++ : 
```c#
int sync_channel_idx = board_shim.get_other_channels ( board_id )[2];
int sync_signal = board_shim.get_current_board_data()[sync_channel_idx];
```