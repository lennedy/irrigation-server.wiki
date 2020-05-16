# The Server

The server implements two tasks: access data base and interconnect clients with controllers.

## Data Base Access
The data base access wasn't yet implemented

## Interconnect Clients With Controllers
Great part to make the interconnection works was developed by [Bronkoknorb](https://github.com/Bronkoknorb) in the [oh-balcony-server](https://github.com/oh-balcony/oh-balcony-server) repository.
My job here was basically adapt [Bronkoknorb](https://github.com/Bronkoknorb) code to produce data to communicate with controllers and clients.

### Clients Communication
The clients communication is necessary to send the data below

Data do be send to clients:
1. Automatic:boolean
2. ActiveAreas{ActiveArea0:boolean, ActiveArea1:boolean, ActiveArea2:boolean, ActiveArea3:boolean}
3. ActiveTime{Area0{NextActive:String, BeforeActive:String, NowActive:String}, Area1{NextActive:String, BeforeActive:String, NowActive:String}, Area2{NextActive:String, BeforeActive:String, NowActive:String}, Area3{NextActive:String, BeforeActive:String, NowActive:String}}
4. Tanks{Tank0:float}
5. Humity{Area0{sensor0:float, sensor1:float, sensor2: float}, Area{sensor0:float, sensor1:float, sensor2: float}, Area2{sensor0:float, sensor1:float, sensor2: float}, Area3{sensor0:float, sensor1:float, sensor2: float}}
6. OtherSensors{Pressure, Flow} 

