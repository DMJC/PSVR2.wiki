# Headset Gyroscope Variables

These values are populated by sending interrupt requests to interface 8 on the headset. The headset returns a hex string which is then broken up into an array. Values seem to be 16-bit unsigned Integers. from -9000 to +9000.

|Location | Description | Purpose/Notes |
|---|---|---|
| 32-33 | Unknown | Test |
| 34-35 | Timer Value | Test |
| 36-37 | Pitch Up/Down | Test |
| 38-39 | Roll Left/Right | Test |
| 40-41 | Zero Value | Test |
|**Acceleration Values**|
| 42-43 | Accel | Test |
| 44-45 | Unknown | Test |
| 46-47 | Unknown | Test |
| 48-49 | Counter Value | Decrements |
| 50-51 | Unknown | Test |
| 52-53 | Static Value of 1 | Likely tracks a state |
| 54-55 | Unknown Value | Test |
| 56-57 | Unknown Value | Test |
| 58-59 | Counter Value | Decrements |
| 60-61 | Pitch up/Down | Test |
| 62-63 | Roll Left/Right | Test |
| 64-65 | Looking Up/Back | Negative when you look up further than 90 degrees |
| 66-67 | Static Value of 0 | Likely tracks a state or end of group |
| 68-69 | Accel Pitch | Tracks Acceleration of Pitch Change |
| 70-71 | Accel Yaw Left/Right | Tracks Acceleration of Yaw Left/Right |
| 72-73 | Counter | Increments |
| 74-75 | Static Value of 0 | Likely tracks a state or end of group |
| 76-77 | Counter Fast | Increments quickly |
| 78-79 | Unknown | Test |
| 80-81 | Unknown | Test |
| 82-83 | Unknown | Test |
| 84-85 | Unknown | Test |
| 86-87 | Unknown | Test |
| 88-89 | Unknown | Test |
| 90-91 | Unknown | Test |
| 92-93 | Unknown | Test |
| 94-95 | Unknown | Test |
| 96-97 | Unknown | Test |
| 98-99 | Unknown | Test |
| 100-101 | Unknown | Test |
| 102-103 | Unknown | Test |
| 104-105 | Unknown | Test |
| 106-107 | Unknown | Test |
| 108-109 | Unknown | Test |
| 110-111 | Unknown | Test |
| 112-113 | Unknown | Test |
| 114-115 | Unknown | Test |
| 116-117 | Unknown | Test |
| 118-119 | Unknown | Test |
| 120-121 | Unknown | Test |
| 122-123 | Unknown | Test |
| 124-125 | Unknown | Test |
| 126-127 | Unknown | Test |
| 128-129 | Unknown | Test |