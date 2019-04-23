In order to realize a wireless communication between a Raspberry PI and an Arduino UNO through two Xbees, we use Raspberry as emitter and Arduino as listener. Codes are available on the Internet for the implementation of Xbee on Arduino, while that of Raspberry is more complicated. The following is a temporary solution:

**Components**: Xbee->Xbee USB adapter->Raspberry

**Correspondance**: send "1" -> receive "49", send "2" -> receive "48" or "49", ... 
(we believe that there exists a type conversion problem but cannot resolve it, so _c'est à toi de jouer_)

**Codes**: 


    #include "components/serialport.h"
    
    using namespace std;
    
    int main() {
        CSerialPort sp;
    
    
        if (sp.open("/dev/ttyUSB0",9600)!=-1){
            cout<<"port opened"<<endl;
    
            while (true){
            cout<<sp.puts("1")<<endl;
            delayMicroseconds(500000);}
    
        }
        else {cout<<"not ok"<<endl;}
    
    
    }