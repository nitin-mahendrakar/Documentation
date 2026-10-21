[ What is Docker ]
(--) Any Application Runs Across All Operting System With Docker

[ Docker Client & Docker Server & Docker HUB ]
    ( Docker Client )
    - that tool we are goint to issue commands;

    ( Docker Server )
    - tool that is responsible for creating images,
      running containers, etc.    
    - check locally in DockerHUB If not Found Download The Image 
      from Server.

[ Docker HUB ]
( -- ) dockerhub = [ ...images ]

[ docker run hello-world ]
( -- ) Command --> Docker Client --> Docker Server --> Docker HUB --> RUNS
    ( not found  package )
    DockerHUB --> online ---> download --> RUNS

[ Docker Image ]
    namespacing = /bin /dev /usr /home ...etc.

    [ linux filesystem namespacing ]
    [         Startup Command      ] 

[ Docker Container ]
    [    Running process  ]
    [        Kernel       ]
    [ RAM , NETWORK , CPU ]
    [   Image FileSystem  ] // need hardrive for this segment in hard-drive.
    [   Busybox, alpine   ]

[ docker list images || containers ]
    (cmd) --> docker images
    (cmd) --> docker ps || docker container list

[ docker run image ]

    create container  = (cmd) --> docker create hello-world
    start container  = (cmd) --> docker start $( docker create hello-world )

[ docker exec -it $(containerid) $(terminalname)
    
    docker exec -it ab7335 bash  --> creates a terminal inside the container.

    $ 

[  docker run redis ]

    docker run redis -p 6379:6379 

    1) Search Image In Docker Hub.
    2) if not found download the image with docker server.
    3) container 6379 wale traffic system ke 6379 wale port pe bhejo.



