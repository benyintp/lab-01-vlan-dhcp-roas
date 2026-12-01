# lab-01-vlan-dhcp-roas
# Lab 01: Segmentación de Red de Sucursal (VLANs, Trunk 802.1Q, ROAS y DHCP)

## ¿Por qué aislé la VLAN de "Caja POS" y no la uní con Administración?

Desde mi perspectiva como técnico TI, separar la red de **Cajas POS (`VLAN 20`)** de **Administración (`VLAN 10`)** responde a criterios de continuidad operativa, ciberseguridad y rendimiento:

* **Contención de fallas y continuidad operativa:** Si ocurre un problema lógico en un área (como saturación de tráfico o un error de red en oficina), el aislamiento por VLAN evita que afecte directamente a las cajas POS. En redes empresariales es clave anticiparse a posibles fallas con planes de prevención para no perder ventas, datos ni tiempo operativo.
* **Ciberseguridad y protección de pagos (Capa 2 y Capa 3):** Si un PC administrativo se infecta por correo o USB, el malware no ve directamente a las cajas POS en Capa 2. Además, en Capa 3 se puede restringir el tráfico entre ambas VLANs mediante **ACLs o Firewall** (alineado a buenas prácticas de **PCI-DSS**), protegiendo las transacciones y la información confidencial del negocio.
* **Mejor rendimiento y administración:** Evita que los dispositivos y el tráfico de oficina (navegación, descargas, impresoras, broadcasts) saturen el flujo crítico de red de las cajas, facilitando la gestión ordenada por área.

## Escalabilidad y Alta Disponibilidad (Mejora futura)
En redes corporativas más grandes, y según el presupuesto disponible, se puede evolucionar esta topología agregando un segundo router configurado con **Redundancia de Gateway (HSRP/VRRP)** y switches adicionales como contingencia, eliminando puntos únicos de falla.

## Esquema de Red Implementado
| VLAN | Área | Subred | Gateway (`R1`) |
| :---: | :--- | :--- | :--- |
| 10 | ADMIN | `192.168.10.0/24` | `192.168.10.1` |
| 20 | POS_CAJAS | `192.168.20.0/24` | `192.168.20.1` |
| 30 | SOPORTE_TI | `192.168.30.0/24` | `192.168.30.1` |
| 99 | NATIVA (Trunk) | — | — |
