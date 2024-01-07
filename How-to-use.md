### The project
```mermaid
graph BT;
	LEDP[LED_put.py]
	API_SERVER[api server]
	PI[raspberry pi]
	Spi[SPIDEV0.0]
	LED[WS2813]
	LEDP -. put .-> API_SERVER;
	Iot-Device -. get .-> API_SERVER;
	API_SERVER-. rgb data .-> Iot-Device;
	subgraph Iot-Device
	PI-->Spi;
	Spi-->LED
	end
```
### docker workflow
```mermaid
graph LR;
	classDef green stroke:#0f3
	classDef Blue stroke:#05f
	subgraph User
		
    	Dockerfile-->push[Commit to\nGithub];
    end
    
    push.->GA;
    
    subgraph Github
    	direction TB
    	GA[Github actions\nBuilds Docker]:::Blue;
    	DH[Pushes to\nDockerhub]:::Blue;
    	GA-->DH;
    end
    
    
    DH.->PI;
    
    subgraph Pi
	    direction TB
    	PI[Raspberry pi\nPulls \nfrom dockerhub]:::green;
    	APP[Pi runs \ncontainer]:::green;
		PI-->APP;
	end
```

### How to use `DockerScript`
```mermaid
graph LR;
	classDef red stroke:#f00
    classDef cyan fill:#0ff
    classDef empty width:0px,height:0px;
    start([user input]):::red;
    h[-h help function];
    t[-t add a docker tag];
    c[-c choose docker];
    p[-p];
    u[-u];
    r[-r];
    start-->h & t & c;
    choose{<font color=black>OR}:::cyan;
    t & c --- alpha[ ]:::empty --> choose;
    choose -->|pull| p;
    choose -->|update| u;
    choose -->|run| r;

```
```mermaid
graph RL
	subgraph Pi
	pos[+5v]
	neg[GND]
	data[p10]
	end
	subgraph led
	pos2[+5v]
	neg2[GND]
	data2[data in]
	end
	pos-->pos2
	neg-->neg2
	data-->data2
```
