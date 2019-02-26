we decided that we will turn on the robot before the start of the match and we'll wait for an interrupt in the program. This frees up the processor to do other tasks while we're waiting for that interrupt.

The cable jack works as a button, it is welded from the inside by connecting the two poles negative and positive. When we remove the cable jack, the circuit is falling edge-triggered (high to low transition), it becomes active when the signal goes from high to low, and ignores the low-to-high transition.

The interrupt handling code:
`
        #include <wiringPi.h>
        #include <iostream>
        using namespace std;

        #define	BUTTON_PIN	15

        // We will use 10k ohm resistor with 5V input to the Ground, and a wire to connect BUTTON_PIN to the circuit.
        // The jack cable is connected like a button in series in the circuit.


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
`