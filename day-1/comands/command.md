 1 - Utilizamos o comando kind create cluster para criar um cluster local; por padrão, ele sobe apenas 1 nó (container) atuando como Control Plane.
2 - Criei um cluster com arquivo yaml nele adicionei um control-plane e tambem dois nodes de worker.
3 - Criei um cluster e tambem dentro de um arquivo yaml com dois worker e depois criei uma pod.yaml com uma imagem basica, subi ele verifiquei as configurações e verifiquei em qual worker ele estava. Foi massa!
