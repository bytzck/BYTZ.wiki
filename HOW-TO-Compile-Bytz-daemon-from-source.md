### How To Compile Bytz Daemon fron source
Clone BYTZ<br>
`git clone https://github.com/bytzcurrency/BYTZ.git`  

Change to bytz directory <br>
`cd bytz`  

Buld dependecies<br>
`make -C depends -j (number of cpus)`  

Build bytz<br>
`./autogen.sh`  
```./configure prefix=`pwd`/<host type>/depends```  
`make -j <number of cpus>`