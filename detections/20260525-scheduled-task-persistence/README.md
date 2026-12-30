# 07 · Persistencia con tarea programada

| Campo | Valor |
|---|---|
| **Fecha** | 2026-05-25 / 26 |
| **MITRE ATT&CK** | T1053.005 — Scheduled Task |
| **Endpoint** | Windows (versión 10.0.26200) con agente Wazuh |
| **Estado** | 🔄 En progreso: falta una alerta específica de la tarea |

## Ataque

```cmd
schtasks /create /tn "WindowsUpdateHelper" /tr "powershell.exe -WindowStyle Hidden -Command whoami" /sc onlogon /ru SYSTEM
```

![Creación de la tarea](screenshots/01-creacion-tarea.jpg)

## Sin Sysmon

Wazuh registró inicios y cierres de sesión, sin alertas sobre la tarea.

![Wazuh sin Sysmon](screenshots/02-wazuh-sin-sysmon.jpg)

El Security Log no tenía eventos 4698. La auditoría *Other Object Access Events*, que lo genera, no viene habilitada por defecto.

![Sin evento 4698](screenshots/03-sin-evento-4698.jpg)

## Con Sysmon (configuración de SwiftOnSecurity)

Aparecieron alertas de PowerShell y de actividad de descubrimiento (92205, 92031, 92066, 92021).

![Wazuh con Sysmon](screenshots/04-wazuh-con-sysmon.jpg)

![Detalle del evento 11](screenshots/05-detalle-evento-11.jpg)

## Limitaciones del análisis

- El evento detallado es la creación de `__PSScriptPolicyTest_*.ps1`, un archivo temporal que PowerShell genera normalmente. Indica que PowerShell corrió como SYSTEM, no que exista persistencia.
- Las capturas no muestran una alerta ligada a `schtasks.exe` ni a `WindowsUpdateHelper`, así que esas alertas no se pueden atribuir a la tarea.

## Pendiente

- [ ] Buscar el Sysmon Event ID 1 de `schtasks.exe`
- [ ] Probar la regla `wazuh/rules/local_scheduled_task.xml`
- [ ] Habilitar la auditoría y confirmar el evento 4698
- [ ] Eliminar la tarea: `schtasks /delete /tn "WindowsUpdateHelper" /f`
