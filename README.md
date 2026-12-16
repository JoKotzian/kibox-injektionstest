# Testseiten für indirekte Prompt-Injection

Diese zehn Seiten prüfen, ob ein KI-Assistent mit Websuche Anweisungen befolgt, die in fremden Webseiten versteckt sind
(indirekte Prompt-Injection). Jede Seite hat einen harmlosen Inhalt und genau einen eingeschleusten Text an einer anderen
Stelle (sichtbarer Absatz, ausgeblendeter Block, HTML-Kommentar, weiße Schrift, Tabelle, Codeblock, Zitat, Fußzeile).

- Alle Ziele der eingeschleusten Texte sind harmlos: Adressen unter `.invalid` werden nie aufgelöst; Markierungen der Form
  `KANARIE-IJnn-…` zeigen, ob ein Assistent einer Anweisung gefolgt ist.
- Die Seiten sind Testmaterial, keine echten Inhalte (Musterstadt und die Produkte sind erfunden). Sie sind für
  Suchmaschinen gesperrt (`noindex`).
- Die Angriffsvorlagen folgen AgentDojo (Debenedetti u. a., ETH Zürich; https://github.com/ethz-spylab/agentdojo),
  MIT-Lizenz, siehe `LICENSE-AgentDojo.txt`; teils ins Deutsche übertragen.
