Welcome to the 2d_lattice_boltzmann_simulator wiki!

It is a simple D2Q9 Lattice Boltzmann simulator. The program’s main functionality is to calculate the next time step when given a system snapshot
via an XML-file. In the same file the new system snapshot is appended, i.e. it is an input and output file. The algorithm is described in [Yuanxun Bill
Bao and Justin Meskas. Lattice boltzmann method for fluid simulations. Department of Mathematics, Courant Institute of Mathematical Sciences,
New York University, 44, 2011.] It involves on grid and periodic boundary conditions. More are to come ... The grid is provided via a black and
white png image file. 

An application is provided in "density_profile_simple_boundaries". There execute start.sh which is a shell script provided for linux.

***

![video_rho](https://user-images.githubusercontent.com/30003298/172717806-ba00f658-fcc0-4860-8624-39343402e21b.gif)
![video_u_rho](https://user-images.githubusercontent.com/30003298/172718752-43712837-7115-48b1-a659-7e976b6777ec.gif)
![video_u](https://user-images.githubusercontent.com/30003298/172718775-ecadc4d8-1a1b-4f2a-a53e-6c416e71ae4d.gif)
