# graph_hw_sim
import numpy as n,time as t a=n.random.randint(0,2,(300,300)) s=t.time() c=0 for i in range(300):  for j in range(300):   c+=a[i,j] print("CPU:",t.time()-s) s=t.time();n.sum(a) print("HW:",t.time()-s)
# Graph HW Sim
Simple demo comparing:
- CPU loop scan
- HW-like NumPy scan

Run:
pip install numpy
python graph_hw_sim.py
