# Scatter plots 

## Basic Scatter plot 


```hansl

open greene11_3.gdt

gnuplot 1 2
```

![Basic](https://user-images.githubusercontent.com/114074441/236967076-f72ebab9-c158-462e-b735-bfceab791837.png)

## Scatter plot with grid 

```hansl 
gnuplot 1 2 { set grid; }
```


![BasicGrid](https://user-images.githubusercontent.com/114074441/236967274-b74c222a-1816-42da-9e07-f4f0d12f855a.png)

## Scatter plot with grid and labels

```hansl
gnuplot 1 2 { set grid; set ylabel "Aggregate income"; set xlabel "Aggregate consumption"; }`
```

![BasicGridLabels](https://user-images.githubusercontent.com/114074441/237029463-655a3450-8b45-4035-9782-4618c42a9504.png)

## Several Scatter plots 

```hansl
open greene7_8.gdt

# the dependent variable in the x axis 

scatters  2 3 4 5 6 7 8 9 10; 1
```

![MultiplotScatter](https://github.com/gretl-project/material-on-gretl/assets/114074441/b8dc3797-b183-4b8e-b48d-13d655d299e7)

