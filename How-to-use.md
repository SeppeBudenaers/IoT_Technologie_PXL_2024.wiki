### Basic schematic
Basic schematic of the docker workflow:

```mermaid
graph LR;
	classDef green stroke:#0f3
	classDef Blue stroke:#05f
	subgraph User
		
    	Dockerfile-->push[Commit to\nGithub];
    end
    
    push-->GA;
    
    subgraph Github
    	direction TB
    	GA[Github actions\nBuilds Docker]:::Blue;
    	DH[Pushes to\nDockerhub]:::Blue;
    	GA-->DH;
    end
    
    
    DH-->PI;
    
    subgraph Pi
	    direction TB
    	PI[Raspberry pi\nPulls \nfrom dockerhub]:::green;
    	APP[Pi runs \ncontainer]:::green;
		PI-->APP;
	end
```

### How to use the bash script?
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

