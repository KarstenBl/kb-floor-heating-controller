# Home Assistant-Dashboard für das Badezimmer

Das Lovelace-Dashboard in [`og-climate-dashboard.yaml`](og-climate-dashboard.yaml) steuert `climate.og_esp32_wroom_bad`. Die Thermostatkarte regelt die Temperatur; die kompakte Kachel darunter ermöglicht die Auswahl von HOME, AWAY oder BOOST. Eine separate HVAC-Modusauswahl entfällt, damit auf dem Smartphone mehr Platz für die Temperaturregelung bleibt.

## Konfigurierte Klimawerte

Die Werte entsprechen dem Kanal `bad` in `config.yaml`:

| Einstellung | Wert |
|---|---|
| Home-Assistant-Entity | `climate.og_esp32_wroom_bad` |
| Temperatursensor | OG Bad |
| Standard-Voreinstellung | HOME |
| HOME | 22 °C |
| AWAY | 19 °C |
| BOOST | 24 °C |
| Einstellbarer Temperaturbereich | 10–30 °C |
| Temperaturschritt | 0,1 °C |
| Modus der Voreinstellungen | HEAT |

Der Thermostat stellt außerdem den Modus OFF bereit. Die Zieltemperatur kann im Dashboard innerhalb des angegebenen Bereichs angepasst werden; der ESPHome-Thermostat stellt beim Start seine gespeicherten Werte wieder her.

So fügen Sie es zu Home Assistant hinzu:

1. Kopieren Sie `og-climate-dashboard.yaml` in Ihr Home-Assistant-Konfigurationsverzeichnis nach `dashboards/og-climate-dashboard.yaml` (legen Sie den Ordner `dashboards` bei Bedarf an).
2. Ergänzen Sie `configuration.yaml` um folgenden Eintrag:

   ```yaml
   lovelace:
     dashboards:
       og:
         mode: yaml
         title: Klima OG
         icon: mdi:shower
         show_in_sidebar: true
         filename: dashboards/og-climate-dashboard.yaml
   ```

3. Starten Sie Home Assistant neu. Das Dashboard erscheint in der Seitenleiste und ist im Browser unter `http://<home-assistant-Adresse>:8123/dashboard-og` erreichbar.
4. Öffnen Sie den Link auf dem Smartphone im Hochformat. Für den schnellen Zugriff können Sie im Browser-Menü „Zum Startbildschirm hinzufügen“ wählen.

Beispiele für den direkten Zugriff:

- `http://192.168.178.9:8123/dashboard-og`
- `http://homeassistant.local:8123/dashboard-og`
