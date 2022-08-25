 # VIRTUAL IMPLEMENTATION 





| AUTOMATIC SANITIZER |

![expo 3](https://user-images.githubusercontent.com/105410339/181297817-d0637e06-6416-4c8e-bcde-6186af0350a4.jpeg)
  

| PILLS DISPENSER |
 
![ooooo](https://user-images.githubusercontent.com/105410339/181305740-31c06679-052d-4bf4-b704-308056d98824.jpeg)



| OINMENT DISPENSER |

![image](https://user-images.githubusercontent.com/105410339/181303972-9caae29c-121f-4e67-b0e3-e253b14e2700.png)



## MOTOR SIZING AND ADAPTER CALCULATIONS 
    # Pills dispenser 
    v = l*b*h  
      = 9 * 5 * 5
       = 225 cm^3
    density = d = m/v
    density of acrylic sheet = 1.19 g/cm^3
      m = 1.19 * 2.25
       m = 267.75 gm
       m = 0.267 kg

    F = mu * m
      = 0.5 * 0.267
     = 0.314kgcm/s^2
    
    Torque=f*r
          T=0.134*9*10^-3
        T=1.2kgcm^2/s^2

    # Hand sanitizer
      V=l*b*h
       =3*2*2
      V=12cm^3
         d=m/v
      m=12*1.19
       =14.28gm
       m=0.01428kg
      F=um*m
       =0.5*0.01428
       F=0.00714kgcm/s^2
       Torque = T = F * r 
              =0.007*3*10^-3
           T= 2.1kgcm^2/s^2 

    # Ointment Dispenser
       V=l*b*h
         =4*4*5
        v =80cm^3
         m=d*v
          =80*1.15
         m=0.092kg
      where F = u * m
              = 0.7 * 0.092
              F = 0.644kgcm/s^2
   T = F * r
        = 0.64 * 0.2*10^-3
           = 1.28kgcm^2/s^2 

   # MODEL
      Mass of the  total model = m = 3.2kg
                  Torque = T = F * r 
                      F = Force
                       r = radius
                         where F = u * m
                               = 0.85 * 3.2
                                      F= 2.72kgcm/s^2
                                T = F * r
                                   = 1.87 * 2.72
                                    T = 4.9kgcm^2/s^2 
           #   Motor sizing
                4 Dc motors = 200 rpm
                         Adapter = 9v
                             current = 2A

## FINAL MODEL 
     
![image](https://user-images.githubusercontent.com/105410339/186093444-f0ba99ed-3eae-4e5a-8937-ce2cb7126dc6.png)



