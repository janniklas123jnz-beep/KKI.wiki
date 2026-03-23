# Simulationen

Diese Seite dokumentiert alle Simulationsskripte des KKI-Projekts.

Zurück zur [[Home]].

## Inhalte des Repositories

| Datei | Zweck |
| --- | --- |
| `kooperation_test.py` | Minimaler Proof of Concept mit zwei Agenten |
| `kooperation_visual.py` | Visualisierte Zwei-Agenten-Simulation mit Graph-Ausgabe |
| `schwarm_simulation.py` | Zentrale Schwarm-Simulation mit mehreren Agenten und Defektoren |
| `schwarm_100.py` | Skalierung auf 100 Agenten |
| `schwarm_cluster.py` | Simulation mit Cluster- und Netzwerkdynamik |
| `schwarm_invasion.py` | Resilienz-Test gegen spätere Invasion durch Defektoren |
| `schwarm_polarisierung.py` | Experiment zu Polarisierung, Konsensbildung und Lagerdynamik |
| `schwarm_parameterstudie.py` | Vergleichsstudie zu Netzwerkparametern gegen Polarisierung |
| `schwarm_adaptive_netzwerke.py` | Vergleichsstudie zu adaptivem Rewiring auf Basis von Reputation und Meinungsnähe |
| `schwarm_invasive_netzwerke.py` | Vergleichsstudie zu adaptiven Netzwerken unter Invasions- und Stoerungsszenarien |
| `schwarm_commitment_resilienz.py` | Vergleichsstudie zu adaptiven Netzwerken unter Manipulations- und Commitment-Angriffen |
| `schwarm_vertrauens_benchmark.py` | Benchmark fuer Vertrauensstrategien wie Reputation, Commitment, Meinung und hybride Mischungen |
| `schwarm_grossstudie.py` | Kombinierte Grossstudie ueber Polarisierung, Invasion und Commitment-Angriffe auf gemeinsamer Agenten-Grund-DNA |
| `schwarm_anti_polarisierung.py` | Vergleichsstudie fuer Brueckenagenten, Mittelzonen-Moderation und hybride Anti-Polarisierungsstrategien |
| `schwarm_gekoppelte_abwehr.py` | Architekturvergleich fuer gekoppelte Anti-Polarisierungs-, Invasions- und Commitment-Abwehr |
| `schwarm_rollenspezialisierung.py` | Rollenstudie fuer gemeinsame Agenten-DNA mit Brueckenbauern, Waechtern und Rollenmix |
| `schwarm_rollenlernen.py` | Verfeinerte Lernprofilstudie fuer Vermittler, Analytiker und adaptive Rollenprofile |
| `schwarm_rollenwechsel.py` | Studie fuer dynamische Rollenwechsel und adaptive Aufgabenverteilung im Schwarm |
| `schwarm_missionsziele.py` | Studie fuer explizite Teamaufgaben wie Konsensbildung, Wissensaustausch und Abwehr |
| `schwarm_missionskonflikte.py` | Studie fuer Arbitration und Zielkonflikte zwischen konkurrierenden Missionen |
| `schwarm_arbeitsketten.py` | Studie fuer mehrstufige Teamaufgaben und Aufgabenabhaengigkeiten im Schwarm |
| `schwarm_arbeitszellen.py` | Studie fuer spezialisierte Workflow-Zellen und Uebergabemechanismen im Schwarm |
| `schwarm_arbeitszellen_parallel.py` | Studie fuer parallele Workflow-Zellen und koordinierte Ressourcenteilung im Schwarm |
| `schwarm_faehigkeitscluster.py` | Studie fuer heterogene Faehigkeitscluster und asymmetrische Ressourcenbudgets im Schwarm |
| `schwarm_engpassmanagement.py` | Studie fuer Bottleneck-Management und prioritaetsbasierte Ressourcen-Umlenkung zwischen Zellclustern |
| `schwarm_meta_koordination.py` | Studie fuer hierarchische Meta-Koordination zwischen Zellclustern und Missionslagen |
| `schwarm_manipulationsresistenz.py` | Studie fuer Promptinjektion, Manipulation und strategische Fehlinformation gegen Cluster und Meta-Koordination |
| `schwarm_spezialfaehigkeiten.py` | Studie fuer emergente Spezialfaehigkeiten aus gemeinsamer Agenten-DNA durch adaptives Gruppenlernen |
| `schwarm_fehlerisolation.py` | Studie fuer Fehlerisolation, Quarantaene und Vertrauensabschirmung kompromittierter Teilzellen |
| `schwarm_wiederanlauf.py` | Studie fuer Wiederanlauf, Resynchronisation und Rekonfiguration nach Zell- und Cluster-Ausfaellen |
| `schwarm_integrationsstudie.py` | Finale integrierte Grossstudie ueber Heterogenitaet, Engpaesse, Angriffe, Isolation und Wiederherstellung |
| `schwarm_interaktionsmodelle.py` | Vergleichsstudie fuer bounded-confidence, vertrauensgewichtete, gedaechtnisbasierte und adaptive Hybrid-Interaktionsmodelle |
| `schwarm_modellwechsel.py` | Vergleichsstudie fuer situativen Wechsel zwischen Interaktionsmodellen je nach Polarisierung, Konsens und Manipulationsstress |
| `schwarm_beziehungsgedaechtnis.py` | Studie fuer langfristige Beziehungshistorien, stabile Bindungen und kooperative Kerne im Schwarm |
| `schwarm_gruppenbildung.py` | Studie fuer emergente Proto-Gruppen und Funktionsgruppen aus Beziehungsgraphen, Rollen und Faehigkeitsmustern |
| `schwarm_gruppenidentitaet.py` | Studie zur Trennung gemeinsamer Grund-DNA und gruppenspezifischer Overlay-Profile gegen Fragmentierung |
| `schwarm_gruppentalente.py` | Studie zu expliziten Zusatzfaehigkeiten pro Gruppe auf gemeinsamer DNA |
| `schwarm_gruppenhandoff.py` | Studie zu gruppenuebergreifenden Uebergabeprotokollen zwischen Talentgruppen |
| `schwarm_faehigkeitsarbitration.py` | Studie zur Arbitration konkurrierender Talentgruppen mit Missionen, Budgets und Meta-Prioritaeten |
| `schwarm_gruppenrobustheit.py` | Studie zur Robustheit spezialisierter Gruppen gegen Manipulation, Fehlkopplung und Dominanzdruck |
| `schwarm_vorbauphase.py` | Integrierte Vor-Bauphasen-Studie ueber Identitaet, Talente, Handoffs, Arbitration und Robustheit |
| `schwarm_dna_schema.py` | Bauphasen-Studie zu gemeinsamer Grund-DNA, Pflichtkomponenten und explizitem Bauvertrag |
| `schwarm_overlay_module.py` | Bauphasen-Studie zu modularen Zusatzfaehigkeiten als kompatible Overlay-Pakete |
| `schwarm_gruppenbootstrap.py` | Bauphasen-Studie zu Initialisierung, Gruppenzuteilung und frueher Overlay-Koordination |
| `schwarm_protokollstack.py` | Bauphasen-Studie zu mehrstufigen Kommunikations-, Validierungs- und Eskalationsprotokollen |
| `schwarm_handoff_vertraege.py` | Bauphasen-Studie zu formalisierten Handoff-Vertraegen mit Quittierung, Validierung und Eskalation |
| `schwarm_governance_layer.py` | Bauphasen-Studie zu Policy-, Freigabe- und Sicherheitslayern gegen Dominanz und Angriffsoberflaechen |
| `schwarm_werkzeugbindung.py` | Bauphasen-Studie zu kontrollierter Werkzeug-, Speicher- und Umweltkopplung unter Governance |
| `schwarm_laufzeitsupervision.py` | Bauphasen-Studie zu Supervisor-, Watchdog- und Triage-Schichten fuer laufende Gruppenprozesse |
| `schwarm_bauphasen_stresstest.py` | Bauphasen-Studie zum integrierten Stresstest von Fehlstart, Fehlkopplung, Angriff und Recovery |
| `schwarm_bauphasen_blueprint.py` | Bauphasen-Studie zur finalen Blueprint-Synthese aus DNA, Overlay, Governance, Werkzeugen und Supervision |
| `schwarm_runtime_dna.py` | Operative Bauphasen-Studie zu instanziierbaren Laufzeit-Templates auf Basis des finalen Blueprints |
| `schwarm_rollenassembler.py` | Operative Bauphasen-Studie zu Besetzungs- und Montageverfahren fuer Rollen und Gruppen auf Runtime-DNA |
| `schwarm_werkzeugrouting.py` | Operative Bauphasen-Studie zu Capability-Brokern fuer kontrolliertes Routing auf Werkzeuge, Speicher und Umweltzugriffe |
| `schwarm_wissensspeicher.py` | Operative Bauphasen-Studie zu Wissensspeichern und Arbeitsgedaechtnis fuer konsistentes Lernen, Audit und Recovery |
| `schwarm_freigabe_workflow.py` | Operative Bauphasen-Studie zu Freigabe- und Human-in-the-Loop-Schleifen zwischen Governance, Werkzeugen und Wissen |
| `schwarm_supervisor_eingriffe.py` | Operative Bauphasen-Studie zu konkreten Supervisor-Aktionen und Leitplanken zwischen Stabilisierung und Uebersteuerung |
| `schwarm_resilienzbudget.py` | Operative Bauphasen-Studie zu adaptiven Schutzbudgets zwischen operativer Effizienz und maximaler Resilienz |
| `schwarm_sandbox_zellen.py` | Operative Bauphasen-Studie zu Sandbox-Zellen und kontrollierten Ausfuehrungsraeumen zwischen Routing, Wissen und Supervisorik |
| `schwarm_missions_dry_run.py` | Operative Bauphasen-Studie zu Missionsproben und Vorabnahme zwischen Sandbox, Freigabe, Routing und Supervisorik |
| `schwarm_bauphasen_pilot.py` | Operative Bauphasen-Abschlussstudie zur finalen Pilotarchitektur aus Runtime, Routing, Wissen, Sandbox und Dry-Run |
| `schwarm_instanziierungspipeline.py` | Studie zum Uebergang der Pilot-Architektur in konkrete Agenten-Templates, Rollen und Zellstarts |
| `schwarm_wissensbus.py` | Studie zu Wissensbus und Zellsynchronisierung zwischen Instanziierung, Auditpfaden und Recovery |
| `schwarm_werkzeugadapter.py` | Studie zu Werkzeug-Adaptern und IO-Schleusen zwischen Wissensbus, Auditpfaden und realnahen Schnittstellen |
| `schwarm_rollout_protokolle.py` | Studie zu Rollout-Protokollen und Update-Fenstern zwischen Audit-Gateway, Freigaben und Recovery |
| `schwarm_zustandstransfer.py` | Studie zu Zustandstransfer und Wiederanlaufketten zwischen Wissensbus, Rollout und Zellmigration |
| `schwarm_ressourcen_orchestrator.py` | Studie zu Ressourcen-Orchestrator und Budgetzuteilung zwischen Zustandstransfer, Engpass-Triage und Rollout |
| `schwarm_audit_telemetrie.py` | Studie zu Audit-Telemetrie und Nachvollziehbarkeitskanaelen zwischen Ressourcen-Orchestrierung, Diagnose und Recovery |
| `schwarm_sicherheits_policies.py` | Studie zu Sicherheits-Policies und Injektionsabwehrketten zwischen Telemetrie, Governance und realen Schnittstellen |
| `schwarm_schattenbetrieb.py` | Studie zu Schattenbetrieb und Parallelvalidierung zwischen Telemetrie, Sicherheitskette und Live-naher Vorhersage |
| `schwarm_bauphasen_rollout.py` | Finale Rollout-Studie zur ersten realnahen Einfuehrungsarchitektur aus Instanziierung, Sicherheitskette, Schattenvalidierung und Recovery |
| `commitment_protokoll.py` | Commit-Reveal-Verify-Protokoll gegen Manipulation |

## Schnellstart

Kleinstes Beispiel:

