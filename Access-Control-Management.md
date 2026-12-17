# Zugriffs- und Berechtigungsmanagement

## 1. Projektübersicht

Dieses Dokument beschreibt ein beispielhaftes
Konzept für rollenbasierte Zugriffskontrolle (RBAC)
im fiktiven Unternehmen SecureTech GmbH.

Ziel ist es, den Zugriff auf Unternehmenssysteme
und vertrauliche Informationen auf berechtigte
Personen zu beschränken.

## 2. Unternehmensinformationen

**Unternehmen:** SecureTech GmbH (fiktiv)

**Branche:** IT-Dienstleistungen

**Anzahl der Mitarbeitenden:** 50

## 3. Zielsetzung

Die Mitarbeitenden sollen ausschließlich
die Zugriffsberechtigungen erhalten,
die sie zur Erfüllung ihrer Aufgaben benötigen.

Nicht benötigte Berechtigungen sollen
entzogen oder angepasst werden.

## 4. Rollenbasierte Zugriffskontrolle (RBAC)

Beim Role-Based Access Control werden
Zugriffsberechtigungen anhand definierter
Rollen und Verantwortlichkeiten vergeben.

Die Berechtigungen richten sich nach
den jeweiligen beruflichen Aufgaben.

## 5. Definierte Benutzerrollen

### Rolle 1: IT-Administrator

**Aufgaben:**

- IT-Systeme verwalten
- Server und Anwendungen betreuen
- Benutzerkonten administrieren

**Zugriffsberechtigung:**

Administrativer Zugriff auf ausdrücklich
freigegebene IT-Systeme.

Kein allgemeiner Zugriff auf vertrauliche
Personal- oder Gehaltsdaten.

### Rolle 2: Personalabteilung (HR)

**Aufgaben:**

- Personalunterlagen verwalten
- Mitarbeiterdaten bearbeiten
- Personalprozesse unterstützen

**Zugriffsberechtigung:**

Zugriff auf freigegebene HR-Systeme
und erforderliche Personalinformationen.

### Rolle 3: Mitarbeitende

**Aufgaben:**

- Tägliche Arbeitsaufgaben erledigen
- Freigegebene Geschäftsanwendungen nutzen

**Zugriffsberechtigung:**

Standardzugriff auf Anwendungen,
die für die jeweilige Tätigkeit erforderlich sind.

## 6. Prinzip der minimalen Rechtevergabe

Das Least-Privilege-Prinzip bedeutet,
dass Benutzerinnen und Benutzer nur
die notwendigen Zugriffsrechte erhalten.

Auch administrative Berechtigungen
müssen auf die erforderlichen
Aufgaben und Systeme begrenzt werden.

## 7. Umgang mit Rollenwechseln

Bei einem Wechsel der Abteilung oder
der beruflichen Aufgaben müssen
bestehende Berechtigungen überprüft werden.

Nicht mehr benötigte Zugriffsrechte
sollen entzogen werden.

Neue Berechtigungen dürfen nur nach
entsprechender Freigabe vergeben werden.

## 8. Projektstatus

**Dokumentationsstatus:** In Bearbeitung

**Umsetzungsstatus:** Geplant

Dieses Dokument beschreibt ein
fiktives Berechtigungskonzept.

In einer realen Unternehmensumgebung
wurden keine Zugriffsrechte eingerichtet,
geändert oder entfernt.

## 9. Berechtigungsmatrix

Die folgende Matrix zeigt die beispielhaften
Zugriffsberechtigungen der definierten
Benutzerrollen im Unternehmen SecureTech GmbH.

| Benutzerrolle | IT-Systeme | Personal- und Gehaltsdaten | Geschäftsanwendungen |
|---|---|---|---|
| IT-Administrator | Administration | Kein Zugriff | Standardzugriff |
| Personalabteilung (HR) | Kein administrativer Zugriff | Lesen/Schreiben | Standardzugriff |
| Mitarbeitende | Kein administrativer Zugriff | Kein Zugriff | Standardzugriff |

### Erklärung der Berechtigungen

**Administration:**

Administrative Rechte für ausdrücklich
freigegebene IT-Systeme.

**Lesen/Schreiben:**

Berechtigung zum Lesen und Bearbeiten
freigegebener Informationen.

**Standardzugriff:**

Nutzung von Anwendungen im Rahmen
der jeweiligen beruflichen Aufgaben.

**Kein Zugriff:**

Der Zugriff auf die betreffenden
Informationen ist nicht erlaubt.

### Grundsatz

Alle Berechtigungen müssen nach
dem Least-Privilege-Prinzip vergeben werden.

Zusätzliche Zugriffsrechte benötigen
eine entsprechende Begründung und Freigabe.

Die Matrix ist ein vereinfachtes Beispiel
und wurde nicht in realen Systemen umgesetzt.

## 10. Regelmäßige Zugriffsüberprüfung

Die Zugriffsberechtigungen der Mitarbeitenden
sollen regelmäßig überprüft werden.

Ziel ist es, nicht mehr benötigte oder
unangemessene Zugriffsrechte zu erkennen
und zu entfernen.

### Geplante Kontrollmaßnahmen

- Benutzerkonten regelmäßig überprüfen
- Nicht mehr benötigte Berechtigungen entziehen
- Administratorrechte kontrollieren
- Berechtigungen bei Rollenwechseln anpassen
- Zugänge ausgeschiedener Mitarbeitender deaktivieren
- Ergebnisse der Überprüfungen dokumentieren

**Vorgeschlagenes Prüfintervall:**
Alle drei Monate

**Verantwortlich:**
IT-Sicherheitsteam und zuständige Fachabteilungen

**Umsetzungsstatus:** Geplant

## 11. Genehmigung von Zugriffsrechten

Neue Zugriffsberechtigungen dürfen
nur nach entsprechender Genehmigung
vergeben werden.

### Vorgeschlagener Ablauf

1. Mitarbeitende beantragen eine Berechtigung.

2. Die zuständige Führungskraft prüft
   die geschäftliche Notwendigkeit.

3. Der Antrag wird genehmigt oder abgelehnt.

4. Die IT-Abteilung setzt genehmigte
   Berechtigungen um.

5. Die Berechtigungsvergabe wird dokumentiert.

## 12. Fazit und Projektstatus

Dieses Lernprojekt beschreibt ein
beispielhaftes Konzept für ein
rollenbasiertes Berechtigungsmanagement.

Die definierten Rollen und Berechtigungen
orientieren sich am Least-Privilege-Prinzip.

**Dokumentationsstatus:** Abgeschlossen

**Umsetzungsstatus:** Geplant

Die beschriebenen Maßnahmen wurden
nicht in realen Unternehmenssystemen umgesetzt.

Dieses Dokument dient ausschließlich
Lern- und Übungszwecken.
