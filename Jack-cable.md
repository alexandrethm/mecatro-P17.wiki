We decided that we will turn on the robot before the start of the match and we'll wait for an interrupt in the program. This frees up the processor to do other tasks while we're waiting for that interrupt.

The jack cable works as a button, it is welded from the inside by connecting the negative and positive poles. When we remove the jack cable , the circuit is falling edge-triggered (high to low transition), it becomes active when the signal goes from high to low, and ignores the low-to-high transition.

Pull-up resistors are not a special kind of resistors; they are simple fixed-value resistors connected between the voltage supply (usually +5V) and the appropriate pin, which results in defining the input or output voltage in the absence of a driving signal. A typical pull-up resistor value is 4.7kΩ
( Read more http://www.resistorguide.com/pull-up-resistor_pull-down-resistor/ )

![http://www.resistorguide.com/pull-up-resistor_pull-down-resistor/]( http://www.resistorguide.com/pictures/pull-up-resistor.png)

The interrupt handling code:

    #include <wiringPi.h>
    #include <iostream>
    using namespace std;

    #define	BUTTON_PIN	15

    void launch()
    {
        cout<<"The jack cable is removed"<<endl;
    }
    int main (void)
    {
        wiringPiSetup ();
        wiringPiISR (BUTTON_PIN, INT_EDGE_FALLING, &launch);
        //A falling edge is the high to low transition, launch is a void function called when the jack cable is removed

        // Here we write what we want to execute before we remove the cable

        waitForInterrupt(BUTTON_PIN,-1); // -1 means wait forever
        return 0;
    }