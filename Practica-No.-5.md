# Práctica No. 5

- Creé tres VPC de la siguiente forma:
```
1. VPC-A: CIDR: 10.0.0.0/16
2. VPC-B: CIDR: 172.16.0.0/16
3. VPC-C: CIDR: 192.168.0.0/16
```

- A cada una de ellas crear tres subredes públicas y privadas con el rango que usted elija.
- Luego creé los VPC Peering necesarios para permitir la comunicación entre todas las VPCs.
- Modifique la tabla de route correspondientes.
- Creé un bastión en una subnet pública de cada VPCs (Cree un SG que permita el acceso SSH a 0.0.0/0).
- Copie la llave SSH pública a cada bastión.
- Creé una instancia en una subnet privada de cada VPCs (Cree un SG que permita el acceso SSH **SOLAMENTE** desde el bastión y ICMP desde 0.0.0/0).
- Conectase al bastión y de allí a la instancia privada (Hacer esto por cada VPC).
- Compruebe la comunicación entre las instancias por medio del comando **ping** en cada VPC.