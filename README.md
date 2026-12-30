# Laboratorio de firewall con OPNsense

Laboratorio virtual para practicar segmentación de red, reglas de firewall y diagnóstico. Un equipo cliente sale a Internet únicamente a través de un firewall OPNsense.

## Entorno

| Componente | Detalle |
|---|---|
| Virtualización | Oracle VirtualBox |
| Firewall | OPNsense 26.7 |
| Cliente | Lubuntu 26.04.1 LTS |

```
Internet
   |
[NAT de VirtualBox]
   |  WAN (em0): 10.0.2.15/24
[OPNsense]
   |  LAN (em1): 192.168.1.1/24
[Red interna "LAB"]
   |
[Lubuntu] (IP por DHCP)
```

## Reglas aplicadas en la interfaz LAN

| Regla | Acción | Protocolo | Destino |
|---|---|---|---|
| Block ping 8.8.8.8 | Bloquear | ICMP (IPv4) | 8.8.8.8 |
| Block HTTP | Bloquear | TCP (IPv4) | puerto 80 |
| Permitir LAN | Permitir | cualquiera (IPv4) | cualquiera |

La regla IPv4 por defecto ("Default allow LAN to any rule") se reemplazó por "Permitir LAN" para evaluarla después de los bloqueos.

![Reglas del firewall](capturas/02-reglas.png)

## Pruebas y resultados

### Ping a 8.8.8.8

Antes de la regla respondía; después, 100 % de paquetes perdidos.

![Ping antes y después](capturas/03-ping-bloqueado.png)

### HTTP frente a HTTPS

`http://example.com` termina en *timeout* y `https://example.com` responde 200.

![HTTP bloqueado](capturas/04-http-bloqueado.png)

### Registro del firewall

![Vista en directo](capturas/05-vista-en-directo.png)

## Problema encontrado y solución

**Síntoma:** la regla de bloqueo estaba creada, pero el ping a 8.8.8.8 seguía respondiendo.

**Diagnóstico:** en *Cortafuegos > Diagnósticos > Estadísticas > Reglas* se veía la regla general de permitir evaluándose antes que la de bloqueo.

![Orden incorrecto de las reglas](capturas/06-problema-orden-reglas.png)

**Causa:** ambas reglas usan `quick`, así que gana la primera que coincide. La secuencia de la regla general la dejaba por delante.

**Solución:** dar a la regla general una secuencia mayor (111) y aplicar los cambios.

**Aprendizaje:** las reglas específicas deben evaluarse antes que las generales, y conviene verificar las reglas activas, no solo la lista de la interfaz.

## Alcance y limitaciones

- Es un laboratorio, no una configuración para producción.
- Los bloqueos solo cubren IPv4; la regla que permite IPv6 sigue activa.
- El bloqueo de HTTP es por puerto: no inspecciona el contenido y no afecta servicios web en otros puertos.
