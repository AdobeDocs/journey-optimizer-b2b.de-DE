---
user-guide-title: Dokumentation zu Journey Optimizer B2B Edition
user-guide-description: Erfahren Sie mehr über Adobe Journey Optimizer B2B Edition und darüber, wie Sie sie zum Orchestrieren von Konto- und Käufergruppen-Journeys mithilfe der integrierten generativen KI und branchenführender Automatisierung verwenden können.
source-git-commit: d6d06ea60fad744b200e8c6ab19c16efe8a23d24
workflow-type: tm+mt
source-wordcount: '480'
ht-degree: 77%
---

# Benutzerhandbuch für Journey Optimizer B2B Edition {#user}

+ [Dokumentation zu Adobe Journey Optimizer B2B Edition](guide-overview.md)
+ [Versionshinweise](./release-notes/release-notes.md)
+ Erste Schritte {#get-started}
  + [Journey Optimizer B2B Edition – Überblick](about-journey-optimizer-b2b-edition.md)
  + Einrichten der Umgebung {#admin-setup}
    + [Checkliste einrichten](./setup-ultimate.md)
    + [Namespaces und Schemata](./data/namespaces-schemas.md)
    + [XDM-Feldauswahl](./admin/xdm-field-management.md)
    + [Erlebnisereignisse und -felder](./admin/configure-aep-events.md)
    + [Branding-Domains](./start/branding-domains.md)
    + [E-Mail-Tracking und -Versand](./start/email-protocols.md)
    + [E-Mail-Setup](./start/email-setup.md)
    + [Marketo Engage Journey-Aktionen](./admin/marketo-actions-connect.md)
    + [Benutzerverwaltung](./admin/user-management.md)
  + [Onboarding von Benutzern](./start/get-started.md)
  + [Anmeldung und Startseite](home-page.md)
+ Daten {#data}
  + [Datenverfügbarkeit und Synchronisierungszeitpunkt](./data/data-availability-timing.md)
  + [Exportierte Datensätze](./data/aep-exported-datasets.md)
  + [Datensatzabfragen](./data/aep-query-examples.md)
+ KI-Funktionen {#ai-capabilities}
  + [Übersicht](./ai-coworker/ai-overview.md)
  + [Zugriff aktivieren](./ai-coworker/enable-ai-access.md)
  + [Anleitung zu Fragen](./ai-coworker/question-guidance.md)
  + [Absichtswerte](./ai-coworker/intent-scores.md)
  + CX Enterprise Coworker {#coworker-skills}
    + [Übersicht](./agents/coworker-overview.md)
    + [Zielgruppenkenntnisse für B2B-Konten und Personen](./agents/audience-skills-b2b.md)
    + [Journey-Kenntnisse für B2B](./agents/journey-skills.md)
+ Intelligente Dashboards {#dashboards}
  + [Insights-Dashboard](./dashboards/intelligent-dashboard.md)
  + [Interaktions-Dashboard](./dashboards/engagement-dashboard.md)
  + [Web-Interaktions-Dashboard](./dashboards/web-engagement-dashboard.md)
  + [E-Mail-Leistungsbericht](./dashboards/email-performance-dashboard.md)
  + [Dashboard für Einkaufsgruppen](./dashboards/buying-groups-dashboard.md)
  + [Journey-Dashboard](./dashboards/journeys-dashboard.md)
+ Journey-Verwaltung {#journeys}
  + [Journeys von Konten und Personen](./journeys/journeys-overview.md)
  + [Erstellen und Veröffentlichen einer Journey&#x200B;](./journeys/create-publish-journey.md)
  + {hide-from-toc}[Traffic-Steuerung für Journey](./journeys/journey-traffic-control.md)
  + [Journey-Wiedereintritt](./journeys/journey-re-entry.md)
  + {hide-from-toc}[Journey-Knoten](./journeys/journey-nodes.md)
  + Journey-Knoten {#journey-nodes}
    + [Kontozielgruppe](./journeys/account-audience-nodes.md)
    + [Personenzielgruppe](./journeys/person-audience-nodes.md)
    + [Durchführen einer Aktion](./journeys/action-nodes.md)
    + [Auf ein Ereignis lauschen](./journeys/listen-for-event-nodes.md)
    + [Aufteilen und Zusammenführen von Pfaden](./journeys/split-merge-paths-nodes.md)
    + [Pfade für aufgeteilte Varianten](./journeys/variant-split-paths-nodes.md)
    + [Nächster bester Pfad](./journeys/next-best-path-node.md)
    + [Warten](./journeys/wait-nodes.md)
    + [Externe Knoten](./journeys/external-nodes.md)
  + [Journey-Details](./journeys/journey-details.md)
+ Journey-Inhalt {#journey-content}
  + Marketing-Kanalverwaltung {#channel-marketing}
    + [Einverständnisübersicht](./content/channels-consent-preferences.md)
    + [Ausrichtung des E-Mail-Opt-outs](./content/opt-out-alignment.md)
  + [SMS-Kanal](./content/sms-authoring.md)
  + [WhatsApp-Kanal](./content/whatsapp-authoring.md)
  + E-Mail-Kanal {#email-channel}
    + [Hinzufügen einer E-Mail](./content/add-email.md)
    + [Versandzeitoptimierung](./content/email-send-time-optimization.md)
    + [E-Mail-Erstellung](./content/email-authoring.md)
    + [E-Mail-Inhalt generieren](./content/generate-content-emails.md)
    + [GenStudio-Workflows](./content/genstudio-email-workflow.md)
    + [Dunkler Modus für E-Mail-Design](./content/email-dark-mode.md)
    + [Geregelte Vorlagen](./content/email-authoring-governance.md)
    + [E-Mail-Deduplizierung](./content/email-deduplication.md)
    + [E-Mail-Tracking](./content/email-tracking-manage.md)
  + Web-Kanal {#web-channel}
    + [Übersicht](./content/web-experiences.md)
    + [Web-Erlebnisdesign](./content/web-experience-design.md)
    + [Single Page Applications](./content/web-single-page-applications.md)
  + [Benutzerdefinierte Personalisierungs-Token](./content/personalization-my-tokens.md)
+ Zielgruppen {#audiences}
  + [Experience Platform-Zielgruppen](./audiences/account-audience-overview.md)
  + [Externe Zielgruppen ansprechen](./audiences/target-external-audience.md)
  + [Zugeordnete Zielgruppen des LinkedIn-Kontos](./data/linkedin-account-matched-audiences.md)
  + [XDM-Standardfelder](./admin/field-mapping.md)
  + [Testprofile](./audiences/test-profiles.md)
+ Konten {#accounts}
  + Käufergruppen {#buying-groups}
    + [Überblick](./buying-groups/buying-groups-overview.md)
    + [Lösungsinteressen](./buying-groups/solution-interests.md)
    + [Rollenvorlagen](./buying-groups/buying-groups-role-templates.md)
    + [Standard- und benutzerdefinierte Rollen](./buying-groups/default-custom-roles.md)
    + [Rollenerkenntnisse](./buying-groups/buying-group-role-insights.md)
    + Käufergruppenbewertung {#scoring}
      + [Interaktionswerte](./buying-groups/engagement-scores.md)
      + [Vollständigkeitswerte](./buying-groups/completeness-scores.md)
    + [Käufergruppenphasen](./buying-groups/buying-group-stages.md)
    + [Erstellen von Käufergruppen](./buying-groups/buying-groups-create.md)
    + [Exportieren von Konten](./audiences/account-list-export.md)
    + [In-CRM-Einblicke](./buying-groups/incrm-insights.md)
  + Kontolisten {#account-lists}
    + [Übersicht](./accounts/account-lists.md)
    + [Verwendung in Journey](./accounts/account-lists-journeys.md)
  + Personenlisten {#people-lists}
    + [Übersicht](./audiences/people-lists.md)
    + [Listen statischer Personen](./audiences/people-lists-static.md)
    + [Dynamische Personenlisten](./audiences/people-lists-dynamic.md)
    + [Verwendung in Journey](./audiences/people-lists-journeys.md)
  + Vertriebserlebnis {#sales-experience}
    + [Kontodetails](./accounts/account-details.md)
    + [Käufergruppendetails](./buying-groups/buying-group-details.md)
    + [Personendetails](./accounts/person-details.md)
    + [CRM-Verknüpfung](./accounts/crm-linking.md)
+ Content-Management {#content-management}
  + E-Mails {#emails}
    + [Arbeiten mit E-Mail-Inhalten](./content/emails-list.md)
    + Vorschau und Validierung {#preview}
      + [Simulieren von Inhalten](./content/email-simulate-content.md)
      + [Testen des E-Mail-Renderings](./content/email-test-rendering.md)
      + [Spam-Bericht](./content/email-spam-report.md)
    + [E-Mail-Zusammenarbeit](./content/email-collaboration-tools.md)
  + Assets {#assets}
    + [Übersicht](./content/assets-overview.md)
    + [C2PA-Metadaten](./content/c2pa-metadata.md)
    + Interne Assets {#internal-dam}
      + [Arbeiten mit internen Assets](./content/internal-image-assets.md)
      + [Bearbeiten von Bildern mit Adobe Express](./content/image-edit-adobe-express.md)
    + [Experience Manager – Bild-Assets](./content/aem-assets.md)
  + Vorlagen {#templates}
    + [Content-Governance](./content/template-content-governance.md)
    + E-Mail-Vorlagen {#email-templates}
      + [Überblick](./content/email-templates.md)
      + [Erstellung von E-Mail-Vorlagen](./content/email-template-authoring.md)
      + [Erweiterte HTML-Bearbeitung](./content/email-template-advanced-html.md)
      + [Konvertieren eines Bilds in eine Vorlage](./content/email-template-image-convert.md)
    + Landingpage-Vorlagen (Beta) {#landing-page-templates}
      + [Überblick](./content/landing-page-templates.md)
      + [Landingpage-Vorlagen-Design](./content/landing-page-template-design.md)
  + Fragmente {#visual-fragments}
    + [Überblick](./content/fragments.md)
    + [Erstellen von Fragmenten](./content/fragment-authoring.md)
  + Formulare {#forms}
    + [Übersicht](./content/forms.md)
    + [Formular-Design](./content/form-design.md)
  + Landingpages {#landing-pages}
    + [Übersicht](./content/landing-pages.md)
    + [Erstellen und Veröffentlichen](./content/landing-pages-create-publish.md)
    + [Landingpage-Design](./content/landing-page-design.md)
    + [Landingpage-Inhalte generieren](./content/generate-content-landing-pages.md)
  + Tools für das Design von Inhalten {#content-design}
    + [Inhaltsmodule](./content/content-modules.md)
    + [Strukturkomponenten](./content/structure-components.md)
    + [Inhaltskomponenten](./content/content-components.md)
    + [Benutzerdefiniertes CSS](./content/design-custom-css.md)
  + Marken (Beta) {#brands}
    + [Überblick](./content/brands-overview.md)
    + [Verwalten und Erstellen](./content/brands-manage-create.md)
    + [Generative KI-Modelle](./content/generative-ai-models.md)
  + [Markenthemen](./content/brand-themes.md)
  + [Generative KI für Content](./content/generative-ai-content.md)
  + [Inhaltsauswertung](./content/content-evaluation.md)
  + [Bedingte Inhalte](./content/conditional-content.md)
  + [Barrierefreiheit von Inhalten](./content/accessible-content.md)
  + Personalisierung {#personalization}
    + [Überblick](./content/personalization.md)
    + [Personalisierungssyntax](./content/personalization-syntax.md)
    + [Liste der Hilfsfunktionen](./content/personalization-helper-functions.md)
    + [Script Builder (Beta)](./content/script-builder.md)
+ Administration {#admin}
  + [Governance](./admin/governance.md)
  + [Datenschutzverwaltung](./admin/privacy-management.md)
  + [Persona-Mapping](./admin/persona-mapping.md)
  + Konfigurationen {#configurations}
    + [AEM Assets-Repositorys](./admin/configure-aem-repositories.md)
    + [Absichtsdaten](./admin/intent-data.md)
    + [Gewichtung der Interaktionsbewertung](./admin/engagement-score-weighting.md)
    + [Externe Politikbereiche](./admin/configure-external-actions.md)
    + {hide-from-toc}[Datenströme für die Ereignissammlung konfigurieren](./data/aep-event-collection.md)
  + Kanäle {#channels}
    + [E-Mail-Konfigurationen](./admin/configure-channels-emails.md)
    + [SMS-Konfigurationen](./admin/configure-channels-sms.md)
    + [WhatsApp-Konfigurationen](./admin/configure-channels-whatsapp.md)
    + [Web-Kanalkonfigurationen](./admin/configure-channels-web.md)
    + [Landingpage-Konfigurationen](./admin/configure-channels-landing-pages.md)
    + [Forms-Konfigurationen](./admin/configure-channels-forms.md)
