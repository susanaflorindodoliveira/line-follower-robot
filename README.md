# line-follower-robot
Arduino-based line follower robot using two sensors and motor control logic.

## 🚀 Features
- Detects line using left and right sensors
- Controls motors to follow the path
- Can move forward, turn left, turn right, and stop

## 🧠 Logic
- Both sensors detect line → move forward
- Left sensor off → turn right
- Right sensor off → turn left
- Both off → stop

## 🛠️ Technologies
- Arduino
- C++

## 📂 How to use
1. Upload the code to Arduino
2. Connect sensors to A0 and A1
3. Connect motors to pins 5, 6, 9, 10
4. Place robot on a line track

## 📸 Future Improvements
- Add speed control (PWM)
- Use analog sensors for better precision
- Add obstacle detection
