# Opcode Documentation

## Overview
This document provides detailed information about each opcode, its purpose, and the parameters it uses.

---

## Opcodes

### 0F00: `coop_add_chat_message`
- **Description**: Adds a chat message to the local player, does not send to other players, useful for debugging
- **Parameters**:  
  - `%1s%` - **Message content** (string, max length: 127 characters)
- **Note**: Color embedding formats **{RRGGBB}** or **{RRGGBBAA}** can be used when applicable
- **Example**:  
  ```c
  0F00: coop_add_chat_message "Hello World! {FF0000}Red {0000FF}Blue {FFFFFF66}Semitransparent {FFFFFF00}Invisible"
  ```
// TODO: document every opcode

0F01: coop_get_network_player %1d% ped_handle_to %2d%

0F02: coop_collect_network_players_for_the_mission %1d% %2d% %3d%

0F03: coop_is_network_player_actor_valid %1d%

0F04: coop_update_car_blip_for_network_player %1d% car %2d% is_friendly %3d% display %4d% color %5d% scale %6d%

0F05: coop_remove_car_blip_for_network_player %1d% car %2d% 