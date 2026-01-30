# Recipes API

Dieses Verzeichnis enthält die API-Spezifikation für die Rezepte-App.
Du findest diese in Form einer [Swagger-UI](https://avd-academy-learning-resources-huk-cloud-native-azubis-api.pages.timetoact.ghe.com/). [![Deploy Swagger UI per Branch](https://timetoact.ghe.com/AVD-Academy-Learning-Resources/huk-cloud-native-azubis-api/actions/workflows/deploy-swagger.yml/badge.svg)](https://timetoact.ghe.com/AVD-Academy-Learning-Resources/huk-cloud-native-azubis-api/actions/workflows/deploy-swagger.yml)

## Inhalt

- `openapi.yml`: Die OpenAPI 3.1.0 Spezifikation der REST-API.

## API Beschreibung

Die Recipes API ermöglicht die Verwaltung von Rezepten und deren Zutaten. Sie bietet Endpunkte zum:
- Abrufen aller Rezepte
- Erstellen eines neuen Rezepts
- Abrufen eines spezifischen Rezepts über die ID
- Aktualisieren eines bestehenden Rezepts
- Löschen eines Rezepts

## Server

Die API kann gegen folgende Umgebungen verwendet werden:
- **Local Backend**: `http://localhost:8080` (Standard Backend-Server)
- **Local Backend (Mock)**: `http://localhost:3000` (Mock-Server für die Entwicklung)

## Validierungen

Die Spezifikation enthält Validierungsregeln für:
- Maximale Längen von Strings (ID, Name, Bild-URL)
- Pflichtfelder
- Wertebereiche (z.B. Portionen > 0, Dauer in Minuten > 0)
- Erlaubte Einheiten für Zutaten

## Weiterführende Themen
Über separate Branches und PRs in diesem Projekt sind folgende weiterführende Themen enthalten:
- Paginierung
- ProblemDetails
- HAL (Hypertext Application Language)
- Zutaten als Hauptressource und Verknüpfung als Subressource des Rezeptes mit der Menge
- IBM API Connect - Configuration (beispielhaft, ungetestet)
