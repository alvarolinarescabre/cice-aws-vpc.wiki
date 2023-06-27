# Práctica No. 5

- Creé tres VPC de la siguiente forma:
```
1. VPC-A: CIDR: 10.0.0.0/16
2. VPC-B: CIDR: 172.16.0.0/16
3. VPC-C: CIDR: 192.168.0.0/16
```

- A cada una de ellas crear tres subredes públicas y privadas con el rango que usted elija.
- Luego creé los VPC Peering necesarios para permitir la comunicación entre todas las VPCs.
- Modifique la tabla de route correspondientes
- Creé una instancia en la subnet privada de la VPC creada en esta práctica
- Compruebe la comunicación entre las instancia por medio del comando **ping** en cada VPC.