# Kyrgyzstan law: Constitutional Court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Kyrgyzstan's case law, which global-law reads at `kyrgyzstan/national/caselaw/`.

Acts of the Constitutional Court of the Kyrgyz Republic (Конституционный суд Кыргызской Республики) and of its predecessor in 2011-2021, the Constitutional Chamber of the Supreme Court (Конституционная палата Верховного суда): решения, постановления, заключения and определения, as the Court publishes them in the «Акты» section of constsot.kg. The text is the text layer of each published PDF, in Russian (Kyrgyz where the Court published no Russian text); 374 acts the Court publishes only as scans with no text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`). OCR text is checked (a Russian/Kyrgyz vocabulary test of the Court's typed acts, a decision date that fits the publication date) and held when it fails. One file per act and one commit per act, in date order, dated the day of the act (the day it was published when the act gives no date). Protected matters (minors, family, sexual offences, health, asylum) are left out. Layout: `<court>/<year>/<date>-<kind>-<id>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 1,364 acts from 1994-07-18 to 2026-12-03 (93.7% of the 1,456 acts the Court lists on constsot.kg); 45 held back as protected; 5 published only as scans without a text layer, not yet included (being read by OCR; 37 more held because their OCR-read date did not fit).

The Supreme Court's published practice (sot.kg, act.sot.kg) is not included yet: those sites did not answer from here.
