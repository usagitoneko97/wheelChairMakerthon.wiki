# The motor

## Running the motor with the help of motor driver
After all the wires are connected properly, We can then program the microcontroller to send out signals to drive the motor. The basic idea of stepping the motor using the motor driver is to send out **a pulse of a signal**, or pull the step pin to high and followed by low. 
![motor pulse](http://www.orientalmotor.com/images/stepper-motors/stepper-motor-rotation.jpg)

1 pulse of a signal is equivalent to 1 step of the motor. We can also configure the microsteps of the motor. The smaller the microsteps, the more precise and finer the motor will turn, but more steps are required for 1 complete revolution of the motor. The configuration of the microsteps are shown below for Polulu a4988 driver. 

MS1     |MS2    |MS3	|Microstep Resolution
 ------ |-------|------|--------------------
low	 |Low	 |Low	|Full step           
High	|Low	|Low	|Half step
Low	|High	|Low	|Quarter step
High	|High	|Low	|Eighth step
High	|High	|High	|Sixteenth step

***


To rotate the motor for an indefinite time, the microcontroller should send the pulses in an indefinite loop. Each pulse should follow by an amount of delay. That amount of delay will determine the speed of the motor turns.

```c
//---private function----
void pulseMotor(){
    digitalWrite(STEP_PIN, HIGH);
    digitalWrite(STEP_PIN, LOW);
}
//----Arduino interface----
void setup(){
    pinMode(STEP_PIN, OUTPUT); 
}
void loop(){
    pulseMotor();
    delay(30);
}
```

## Changing the speed
In our application, it is certain that the period or rather the frequency of the pulses will be frequently changed. Take for example we want to slow down the speed of the motor by half. 
```c
int i;
int period = 100;
void loop(){
    for(i=0; i<100; i++){
        pulseMotor();
        delay(period);
    }
    period += 100;
}
```
What the code above does is, every 100 steps, the period of the motor will be increased by 100. You'll observe that the speed of the motor will slow down after 100 steps, which is what we expect.

### Ramping up/down motor to change the speed
Now let's assume the following code
```c
int i;
void loop(){
    for(i=0; i<100; i++){
        pulseMotor();
        delay(300);
    }
    for(i=0; i<100; i++){
        pulseMotor();
        delay(20);
    }
}
```
The above code is somewhat similar to the previous code, except that now the period will change from 300ms to 20ms. In other words, the speed will dramatically increase suddenly. Now if you upload the code and run, the motor will start to jerk, until the 100 steps of period 20ms are passed, then the motor will start turning with the period of 300ms. 

To overcome the issue, the period must ramp up or down to the desired period instead of directly assign the new period. The example of ramping down the period is shown below with the initial period is 300, and the required period is 20.

```c
#define RAMP_RATE 2
int period;
void rampMotorTo(int delayValue){
    while(period > delayValue){
        pulseMotor();
        delay(period);
        period += RAMP_RATE;
    }
}
void loop(){
    period = 300;
    for(i=0; i<100; i++){
        pulseMotor();
        delay(period);
    }
    rampMotorTo(20);
    for(i=0; i<100; i++){
        pulseMotor();
        delay(period);
    }
}
```
### Ramping up linearly
Now there's 1 more thing that we haven't consider. The way we increase our motor frequency is by adding the `RAMP_RATE` linearly, that also means that the frequency of the motor is increasing exponentially since `f = 1 / t`. If you decrease the ramp rate, it's easier to observe that the acceleration is not constant throughout the ramping of the motor. This will cause a problem when the ramp rate is high, the similar problem that we discussed earlier will happen since the sudden change of frequency of the motor is happening. The solution for this will be increasing the period exponentially so that the frequency is increasing linearly. The example below shows how to increase the period exponentially. 

```c
#define RAMP_RATE 2
int period;
void rampMotorExp(int delayValue){
    uint32_t initialDelay = 72000000 / (ACCELERATION * period);
    while(period > delayValue){
        pulseMotor();
        delay(period);
        initialDelay += RAMP_RATE;
        period = 72000000 / (ACCELERATION * initialDelay);
    }
}
void loop(){
    period = 300;
    for(i=0; i<100; i++){
        pulseMotor();
        delay(period);
    }
    rampMotorExp(20);
    for(i=0; i<100; i++){
        pulseMotor();
        delay(period);
    }
}
```