# Welcome to the SHA256-90R wiki!
A fully pipelined 90-round variant of SHA-256 optimized for FPGA throughput and constant-time operation.

# SHA256-90R Compression Function

The SHA256-90R variant extends the standard SHA-256 from 64 to 90 rounds, 
while implementing a fully pipelined hardware design for one-hash-per-cycle throughput.

---

## Message Schedule

![equation](https://latex.codecogs.com/svg.latex?W_t%20%3D%20%5Cbegin%7Bcases%7D%20M_t%20%26%200%20%5Cleq%20t%20%3C%2016%20%5C%5C%20%5Csigma_1(W_%7Bt-2%7D)%20%2B%20W_%7Bt-7%7D%20%2B%20%5Csigma_0(W_%7Bt-15%7D)%20%2B%20W_%7Bt-16%7D%20%26%2016%20%5Cleq%20t%20%3C%2090%20%5Cend%7Bcases%7D)

with

![equation](https://latex.codecogs.com/svg.latex?%5Csigma_0(x)%20%3D%20(x%20%5CrotateRight%207)%20%5Coplus%20(x%20%5CrotateRight%2018)%20%5Coplus%20(x%20%5Cgg%203))

![equation](https://latex.codecogs.com/svg.latex?%5Csigma_1(x)%20%3D%20(x%20%5CrotateRight%2017)%20%5Coplus%20(x%20%5CrotateRight%2019)%20%5Coplus%20(x%20%5Cgg%2010))

---

## Round Function

For each round \( t = 0,1,\dots,89 \):

![equation](https://latex.codecogs.com/svg.latex?T_1%20%3D%20h%20%2B%20%5CSigma_1(e)%20%2B%20%5Ctext%7BCh%7D(e%2Cf%2Cg)%20%2B%20K_t%20%2B%20W_t)

![equation](https://latex.codecogs.com/svg.latex?T_2%20%3D%20%5CSigma_0(a)%20%2B%20%5Ctext%7BMaj%7D(a%2Cb%2Cc))

State update:

![equation](https://latex.codecogs.com/svg.latex?h%20%5Cgets%20g%2C%20%5Cquad%20g%20%5Cgets%20f%2C%20%5Cquad%20f%20%5Cgets%20e%2C%20%5Cquad%20e%20%5Cgets%20d%20%2B%20T_1%2C%20%5Cquad%20d%20%5Cgets%20c%2C%20%5Cquad%20c%20%5Cgets%20b%2C%20%5Cquad%20b%20%5Cgets%20a%2C%20%5Cquad%20a%20%5Cgets%20T_1%20%2B%20T_2)

---

## Logical Functions

![equation](https://latex.codecogs.com/svg.latex?%5CSigma_0(x)%20%3D%20(x%20%5CrotateRight%202)%20%5Coplus%20(x%20%5CrotateRight%2013)%20%5Coplus%20(x%20%5CrotateRight%2022))

![equation](https://latex.codecogs.com/svg.latex?%5CSigma_1(x)%20%3D%20(x%20%5CrotateRight%206)%20%5Coplus%20(x%20%5CrotateRight%2011)%20%5Coplus%20(x%20%5CrotateRight%2025))

![equation](https://latex.codecogs.com/svg.latex?%5Ctext%7BCh%7D(x%2Cy%2Cz)%20%3D%20(x%20%5Cland%20y)%20%5Coplus%20(%5Clnot%20x%20%5Cland%20z))

![equation](https://latex.codecogs.com/svg.latex?%5Ctext%7BMaj%7D(x%2Cy%2Cz)%20%3D%20(x%20%5Cland%20y)%20%5Coplus%20(x%20%5Cland%20z)%20%5Coplus%20(y%20%5Cland%20z))

---

## Differences from Standard SHA-256

- Number of rounds extended to **90** instead of 64:  
  ![equation](https://latex.codecogs.com/svg.latex?t%20%3D%200%2C%201%2C%20%5Cdots%2C%2089)

- Message schedule \( W_t \) expanded up to \( W_{89} \).

- Round constants \( K_t \) extended with **26 additional values** beyond the original 64.

- Fully **pipelined** design: each round maps to a dedicated stage, achieving  
  **one hash per clock cycle** throughput after pipeline fill.
