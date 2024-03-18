`abb_motion_program_exec` works by creating a simple interpreter on the robot. The interpreter is written in RAPID and is installed using the setup instructions provided with the software. The Python module is used to create a list of commands, and these commands are converted to a binary file made up of a flat float32 array. The file is then downloaded to the robot RAM drive. The Python module triggers the robot to begin executing the RAPID program once the file is ready and downloaded to the robot. The RAPID software reads through the binary float32 file and runs the commands.

Each command has the following binary format:

| Field | Type | Description |
| ---   | ---  | ---         |
| command_number | FLOAT32 | The sequence number of the command. Must be strictly increasing |
| command_opcode | FLOAT32 | The opcode of the command. The opcode selects which command to execute |
| params | x | Variable number of parameters following the opcode. Byte length must be divisible by 4 |

The parameters are variable length containing the data required to execute the command.
The parameters are generally FLOAT32, but can also be other data types such as strings.
All data must be aligned to 4 bytes. Strings must be padded to maintain this alignment.

The list of commands can also be converted to RAPID code

## Adding new commands

Adding new motion program commands requires the following steps:

- Review existing commands. See `commands.py` and `egm_commands.py` for the existing commands in `src/abb_motion_program_exec/commands`. Each command is implemented as a class with methods to write the binary parameters and to generate RAPID code. Utility functions for writing parameters can be found in `util.py` and `rapid_types.py`.
- Select an opcode that is not being used by the existing commands.
- Implement the new class for the new command with the selected opcode.
- Add your class to the `MotionProgram` class in `src/abb_motion_program_exec/abb_motion_program_exec_client.py`. For example, the MoveJ command
  is added to the class using `MoveJ = command_append_method(commands.MoveJCommand)`
- Add the decoding function for your command to `robot/HOME/motion_program_exec.mod`. The command should use the `try_motion_program_read_num()` to read
  FLOAT32 from the file. The function should execute the command if decoded successfully, and return FALSE if decoding failed.
- Add your command to the CASE statement in `try_motion_program_run_next_cmd()`. This function implements the interpreter by reading the next
  opcode and then executing the appropriate decoder function.

At this point the new command should be successfully implemented. It is highly recommended that the software be tested in
simulation using Robot Studio before using on a physical robot.