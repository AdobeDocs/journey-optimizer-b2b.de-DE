---
title: XDM-Feldverwaltung
description: Verwenden Sie die XDM-Feldverwaltung, um zu steuern, welche Daten für Journey Optimizer B2B Edition verfügbar sind.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# XDM-Feldverwaltung

Experience-Datenmodell (XDM)-Felder sind Schemaelemente, die Daten für das [!DNL Journey Optimizer B2B Edition]-Programm bereitstellen. Verwenden Sie XDM-Felder als Filter und Einschränkungen in Journey-Knoten, bei Einkaufsgruppen und für Inhaltsfunktionen wie E-Mail-Personalisierung und bedingte Inhalte.

Schemata definieren Felder basierend auf standardmäßigen XDM-Profilen. Zu den standardmäßigen XDM-Konfigurationen gehören Einzelprofil, Geschäftskonto und Erlebnisereignis. Relationale Schemata definieren auch Felder, mit denen Sie strukturierte Daten ähnlich wie herkömmliche relationale Datenbanken modellieren können.

Adobe Experience Platform (AEP)-Schemata enthalten in der Regel viele Felder in komplexen Hierarchien. Das Durchlaufen von XDM-Schemastrukturen dauert einige Zeit. Die XDM-Feldverwaltung optimiert die Feldauswahl, indem nur die Felder angezeigt werden, die für Ihre Journeys, Käufergruppen und die Personalisierung relevant sind.  Admins aktivieren diese Felder für die Verwendung in Journey Optimizer B2B Edition und legen fest, ob Felder schreibgeschützt oder bearbeitbar sind.

Admins, die XDM verstehen und mit Dateningenieuren oder Stakeholdern für die Datenmodellierung der B2B-Kundendatenplattform (CDP) zusammenarbeiten, verwenden die folgenden Schritte, um XDM-Felder für [!DNL Journey Optimizer B2B Edition] zu konfigurieren.

## Zugriff auf XDM-Konfigurationen

1. Wählen Sie in der linken Navigation **[!UICONTROL Administration]** > **[!UICONTROL Konfiguration]** aus.

1. Klicken Sie im Zwischenbereich auf **[!UICONTROL XDM-Konfigurationen]**.

   * Verwenden Sie die Registerkarten **[!UICONTROL Standard]** und **[!UICONTROL Relational]**, um neue Felder hinzuzufügen und sie in Journey Optimizer B2B edition verfügbar zu machen.

   * Verwenden Sie die **[!UICONTROL Ereignisse]**, um [bestimmte AEP Experience Events und ihre zugehörigen Felder auszuwählen](./configure-aep-events.md) die für das Journey von Ereignisknoten verwendet werden sollen.

## Unterstützte Feldtypen und Einschränkungen {#field-types-limits}

[!DNL Journey Optimizer B2B Edition] ordnet jedes ausgewählte XDM-Feld einem kompatiblen Feldtyp zu. Der Zieltyp kann eine engere Begrenzung als das XDM-Schema haben. Beispiel: Ein XDM-Zeichenfolgenfeld hat keine standardmäßige Längenbegrenzung, aber [!DNL Journey Optimizer B2B Edition] begrenzt Zeichenfolgenwerte auf 255 oder 2.000 Zeichen.

In der folgenden Tabelle sind die unterstützten XDM-Typen und die Beschränkungen für ihre Werte aufgeführt:

| XDM-Typ | Journey Optimizer B2B Edition-Typ | Beschränkungen |
| --- | --- | --- |
| String | String | 255 Zeichen für [Standard-XDM-Felder](./field-mapping.md). 2.000 Zeichen für andere verwaltete Felder. |
| Zahl (doppelt) | Gleitkomma | Dezimalwerte können gerundet sein. |
| Ganze Zahl, lang, kurz, Byte | Ganzzahl | -2 147 483 648 bis 2 147 483 647 |
| Boolesch | Boolesch | `true` oder `false` |
| Datum | Datum | Jahr 1000 bis 9999 |
| DateTime | DateTime | Jahr 1000 bis 9999 |

Objekt-, Zuordnungs- und Array-Typen werden nicht unterstützt. Aufzählungsfelder verwenden das Limit ihres zugrunde liegenden Typs. Beispiel: Ein Zeichenfolgen-Aufzählungsfeld verwendet die Zeichenfolgenbeschränkung.

Bei benutzerdefinierten Zeichenfolgenattributen von Personen werden Werte über 2.000 Zeichen abgeschnitten. Konto- und Opportunity-Synchronisierung lehnen Übergrenzwerte mit Fehler 610 ab.

## Feldauswahl

>[!IMPORTANT]
>
>Sie können Ihre Feldauswahl jederzeit aktualisieren, indem Sie neue Felder auswählen oder die Auswahl von Feldern aufheben, die Sie nicht mehr benötigen. Wenn Sie eine Journey mit diesem Schema veröffentlichen, sperren Sie die Schemastruktur. Das Löschen oder Umbenennen des Schemas, das Hinzufügen neuer Felder oder das Ändern von Feldtypen wird nicht unterstützt und kann zu Journey-Fehlern führen.

Verwenden Sie die folgende Richtlinie für die Auswahl von Feldern:

* Nur Select-Felder mit [unterstützten Feldtypen](#field-types-limits) und stellen sicher, dass ihre Werte innerhalb der für jeden Typ geltenden Beschränkungen bleiben.
* Sie können neue Felder erst hinzufügen, nachdem ein Schema auf einer Journey verwendet wurde.
* Das Löschen, Umbenennen oder Ändern von Feldtypen kann zu Problemen mit der Journey-Funktionalität führen. Seien Sie beim Bearbeiten von Schemata vorsichtig.
* Umbenennen oder löschen Sie keine Schemata und ändern Sie keine Schlüssel in relationalen Schemata.

### Standardschemata

Auf der Registerkarte _[!UICONTROL Standard]_ können Sie _verwaltete Felder_ und _aktualisierbare Felder_ für die Standardklassen bearbeiten:

* Verwaltete Felder werden in Journeys, Einkaufsgruppen und Personalisierungsfunktionen angezeigt.
* Aktualisierbare Felder dienen als Einschränkungen für die Journey-Knoten _Kontoprofil aktualisieren_ und _Personenprofil aktualisieren_.

![Registerkarte für Standardklassen mit XDM-Konfiguration](./assets/xdm-standard.png){width="600" zoomable="yes"}

Die Liste umfasst zwei Klassen:

* **[!UICONTROL Individuelles XDM-Profil]**
* **[!UICONTROL XDM Business-Konto]**

Zu den angezeigten Informationen zur Klasse gehören:

* Anzahl der verwalteten Felder
* Anzahl der aktualisierbaren Felder
* Zeitpunkt der letzten Aktualisierung

Um Felder aus dem Vereinigungsschema auszuwählen, klicken Sie auf den Klassennamen, um das Auswahldialogfeld Verwaltete Felder zu öffnen. Oder klicken Sie auf das Menü _Mehr_ (**…**) und wählen Sie zwischen verwalteten und aktualisierbaren Feldern.

![Klicken Sie auf das Menüsymbol Mehr , um zwischen verwalteten Feldern und aktualisierbaren Feldern zu wählen](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>Ein Feld muss zunächst _verwaltet“_ kann dann _aktualisierbar_ werden. Die _aktualisierbaren Felder_ die Sie auswählen, müssen in Ihrem vom Benutzer bereitgestellten Schema vorhanden sein. Ihr Schema darf keine erforderlichen Felder enthalten, mit Ausnahme von systemdefinierten Feldern.

#### Verwaltete Felder

Bei Auswahl von **[!UICONTROL Verwaltete Felder]** werden im Dialogfeld _Felder auswählen_ alle konfigurierbaren Felder aufgelistet.

1. Select bietet bis zu 100 Felder für jedes XDM-Schema.

   Filtern Sie _[!UICONTROL angezeigte Liste mithilfe]_ Felds „Suche“ nach Namen. Mit dem Schieberegler **[!UICONTROL Nur ausgewählte Felder anzeigen]** können Sie die aktuellen Auswahlen überprüfen.

   ![Dialogfeld zur Auswahl verwalteter Felder für Standard-XDM-Schemata mit konfigurierbaren Feldoptionen](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. Klicken Sie **[!UICONTROL Speichern]**, um Ihre Auswahl zu bestätigen.

#### Aktualisierbare Felder

Um auszuwählen, welche Felder durch die Aktionen **[!UICONTROL Kontoprofil aktualisieren]** oder **[!UICONTROL Personenprofil aktualisieren]** Journey geändert werden, legen Sie die aktualisierbaren Felder fest.

Bevor Sie aktualisierbare Felder konfigurieren, müssen sie sich in einem benutzerdefinierten Datensatz befinden. Eine exemplarische Vorgehensweise des benutzerdefinierten Datensatz-Workflows finden Sie unter [Erstellen von Datensätzen und Aufnehmen von Daten](https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"} und verwenden Sie die Option **[!UICONTROL Erstellen eines Datensatzes aus einem Schema]**. Mit diesem Datensatz werden aktualisierbare Felder isoliert. Alle aktualisierbaren Felder müssen sich in diesem Datensatz befinden.

>[!IMPORTANT]
>
>Leitplanken für aktualisierbare Felder:
>
>* Schemata : Das Schema muss die primäre Identität der B2B-Person (`b2b.personKey.sourceKey`) verwenden. In der Klasse „XDM Individual Profile“ müssen alle erforderlichen Felder im Schema systemdefiniert sein, z. B. `identityMap` oder `personID`.
>* Datensätze : Verwenden Sie keinen Datensatz, der bereits für einen anderen Zweck verwendet wird. Es empfiehlt sich, dedizierte Datensätze speziell zum Speichern aktualisierbarer Felder zu erstellen. Verwenden Sie für jedes XDM-Schema einen separaten Datensatz.

Erstellen Sie einen Datensatz für ein individuelles Profil und einen anderen für ein Geschäftskonto. Wählen Sie während der Konfiguration jeden neuen Datensatz aus:

1. Wählen **[!UICONTROL unter]** die neue Datenquelle aus, die Sie erstellt haben.

1. Wählen Sie die Felder aus dem ausgewählten Datensatz aus.

   ![Dialogfeld zur Auswahl aktualisierbarer Felder aus Datensätzen in der XDM-Schemakonfiguration](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Speichern]**, um Ihre Änderungen anzuwenden.

### Relationale Schemata

Mit relationalen Schemata können Sie benutzerdefinierte Datenklassen erstellen. Mit Zugriff auf mehrere Datensätze können Sie Klassen erstellen, die speziell auf Ihre Datenanforderungen zugeschnitten sind. Verwenden Sie [relationale Schemata](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/schema/relational#) für Geschäftsentitäten wie Käufe, Lizenzen und Ereignisregistrierungen beim Journey von Entscheidungen und bei der E-Mail-Personalisierung. Sie können bis zu 20 Schemata und bis zu 50 Felder pro Schema auswählen.

Es gibt mehrere Funktionen, die die Verwendung der konfigurierten relationalen Schemata und Felder unterstützen:

* [Content-Personalisierung](../content/personalization.md#custom-datasets)
* [Journey Decisioning (geteilte Pfade)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [Gruppenrollen kaufen](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) (nur B2B-Person)

>[!NOTE]
>
>Diese Funktion unterstützt derzeit kontobezogene und personenbezogene Anwendungsfälle für benutzerdefinierte Objekte, wobei in Zukunft weitere standardmäßige Objektanwendungsfälle unterstützt werden sollen.

Sie können relationale Schemata mit dem Schema-Editor erstellen (navigieren Sie **[!UICONTROL Daten-Management]** > **[!UICONTROL Schemata]** in der linken Navigationsleiste).

>[!BEGINSHADEBOX]

**Schemaanforderungen**

Beim [Erstellen eines Schemas zur Verwendung mit [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/de/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data) sind die folgenden Konfigurationswerte erforderlich:

* Verhalten: Datensatz
* Segmentierung: Aktiviert
* Beziehungstyp: Viele-zu-eins
* Referenzschema: B2B-Konto oder B2B-Person
* Erforderliche Felder: Primärschlüssel, Fremdschlüssel und Versionsdeskriptor
* Zugeordneter Datensatz: Definiert und dem Schema zugeordnet

>[!ENDSHADEBOX]

So wählen Sie relationale Schemafelder zur Verwendung in [!DNL Journey Optimizer B2B Edition] aus:

1. Wählen Sie die Registerkarte **[!UICONTROL Relational]** aus, um Ihre Schemata anzuzeigen.

   ![Registerkarte „Relationale Schemata“ im Schema-Editor mit Feldern zu Geschäftsentitäten für Adobe Journey Optimizer B2B edition](assets/xdm-relational.png){width="600" zoomable="yes"}

1. Klicken Sie **[!UICONTROL Relationales XDM-Schema auswählen]**.

   >[!NOTE]
   >
   >In dieser Beta-Funktionsversion werden nur _Benutzerdefinierte Objekte Konto und Personen - Viele-zu-eins_ unterstützt.

1. Wählen Sie ein relationales Schema aus und klicken Sie auf **[!UICONTROL Weiter]**.

   ![Wählen Sie im Dialogfeld ein relationales Schema aus](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. Geben Sie einen Namespace ein oder verwenden Sie den Standard-Namespace. Klicken Sie auf **[!UICONTROL Weiter]**.

   Sie können den Namespace nur einmal festlegen und diese Aktion nicht rückgängig machen.

   ![Der Standard-Namespace im Dialogfeld Namespace erstellen &#x200B;](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. Prüfen Sie die Felder des relationalen Schemas.

   Klicken Sie auf das Symbol _Info_ ![Info](../assets/do-not-localize/icon-info-light.svg), um die Feldmetadaten anzuzeigen.

1. Wählen Sie die Felder aus, die für Journeys und Personalisierung aktiviert werden sollen.

   Die Plattform wählt automatisch die folgenden erforderlichen Felder aus:

   * Fremdschlüssel
   * Primärschlüssel
   * Versionsdeskriptor

   Filtern Sie _[!UICONTROL angezeigte Liste mithilfe]_ Felds „Suche“ nach Namen. Mit dem Schieberegler **[!UICONTROL Nur ausgewählte Felder anzeigen]** können Sie die aktuellen Auswahlen überprüfen.

   ![Wählen Sie im Dialogfeld Felder für das relationale Schema aus](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Speichern]**.
