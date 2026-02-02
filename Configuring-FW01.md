## Set hostname - 
>     configure
>     set system host-name fw01-jeffrey
>     commit
>     save
>     exit 

## Set up Network interfaces - 
>     configure
>     set interfaces ethernet ethX description "Interface Description" 
>     set interfaces ethernet ethX address "IPAddress/Mask"
>     commit
>     save
>     exit

## Set up Gateway and DNS - 
>     configure 
>     set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
>     set system name-server 10.0.17.2
>     commit
>     save

