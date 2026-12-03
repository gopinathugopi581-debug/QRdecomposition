# Algorithm for QR Decomposition
## Aim:
To implement QR decomposition algorithm using the Gram-Schmidt method.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1.	Intialize the matrix Q and u
2.	The vector u and e is given by

    ![eqn1](./ex4.jpg)

    ![eqn2](./ex6.jpg)

    ![eqn3](./ex3.jpg)

3.	Obtain the Q matrix   
    ![eqn4](./ex1.jpg)
4.	Construct the upper triangular matrix R
    ![eqn5](./ex2.jpg)



## Program:
### Gram-Schmidt Method
''' 

Program to QR decomposition using the Gram-Schmidt method

Developed by:GOpinath

RegisterNumber:26007691

'''

import os

os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np

def QR_Decomposition(A):

    n,m=A.shape
    
    Q=np.empty((n,n))
    
    u=np.empty((n,n))
    
    u[:,0]=A[:,0]
    
    Q[:,0]=u[:,0]/np.linalg.norm(u[:,0])
    
    for i in range(1,n):
    
        u[:,i]=A[:,i]
        
        for j in range(i):
        
            u[:,i]-=(A[:,i]@Q[:,j])*Q[:,j]
        
        Q[:,i]=u[:,i]/np.linalg.norm(u[:,i])
    
    R=np.zeros((n,m))
    
    for i in range(n):
        
        for j in range(i,n):
            
            R[i,j]=A[:,j]@Q[:,i]
    
    print("""The Q Matrix is

""",Q)

    print("""The R Matrix is

""",R)

a=np.array(eval(input()))

QR_Decomposition(a)


## Output
Name:Gopinath n

Ref no:26007691
<img width="1427" height="842" alt="Screenshot 2026-12-03 214409" src="https://github.com/user-attachments/assets/514695cc-37e8-4934-9245-f0e06152ac91" />
<img width="1447" height="838" alt="Screenshot 2026-12-03 214439" src="https://github.com/user-attachments/assets/684692a3-516b-48b3-a367-5cd2ab2649e7" />

<img width="1225" height="418" alt="image" src="https://github.com/user-attachments/assets/d3ebe8b1-472b-4de5-a6fa-9b27e7a0f5f8" />



## Result
Thus the QR decomposition algorithm using the Gram-Schmidt process is written and verified the result.
