# SFDC tool

1. Run SFDC AA-NUM-OCS-2025 report
2. Save page "Webpage, html only"
3. Convert to text by lynx
   $ lynx -dump src.html > src.txt
   $ sed '1,/Case Number.*SBR Group/d; /Grand Totals/,$d' src.txt > casenum
4. Activate kb-env for Ollama
   $ source ~/kb-venv/bin/activate. Activate kb-env for Ollama
5. Run getcase to grab case information in text"
   $ getcase casenum
6. Upload <casenum>.txt to notebooklm
