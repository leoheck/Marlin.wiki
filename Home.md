## PID TUNE CHEAT SHEET

```gcode
# Check current PID values
M503

# Start the PID tune process
M303 E0 S200 C3

Enter new values in terminal
M301 P[xx.xx] I[xx.xx] D[xx.xx]

Save to EEPROM
M500

# Check current PID values
M503
```