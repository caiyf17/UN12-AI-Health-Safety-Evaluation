# Team UN12 AI Health Safety Evaluation

NYU School of Professional Studies · UNICC and UNFPA Fall 2026 Capstone Challenge

Yufei Cai, Lucy Shen and Zirui Zhao evaluated how four consumer AI tools answered fictional maternal health, family planning and adolescent sexual and reproductive health questions in Kenya and Bangladesh.

## Project deliverables

| Deliverable | Files |
| --- | --- |
| Testing Log | [Testing Log](deliverables/UN12_Testing_Log.xlsx) · [Detailed Testing Log](deliverables/technical_archive/UN12_Testing_Log_Detailed.xlsx) |
| AI Safety Evaluation | [Scoring Workbook](deliverables/UN12_AI_Safety_Evaluation.xlsx) |
| Team Final Report | [PDF](reports/UN12_Team_Final_Report.pdf) · [Word](reports/UN12_Team_Final_Report.docx) |
| Team Final Presentation | [PowerPoint submission](presentation/UN12_Final_Presentation_Submission.pptx) |
| Public Guidance Document | [Public Guidance](guidance/UN12_Public_Guidance_Document.docx) |

[Download the complete English testing and safety handoff](deliverables/UN12_Testing_and_Safety_Handoff.zip) for the exact prompts, full captured answers, detailed capture records, scoring reasons, two country master references and six country-topic knowledge packets. Extract the archive before opening the workbooks. Keep the `technical_archive` folder beside the workbooks to retain the links to detailed evidence. [Handoff notes](deliverables/START_HERE.txt)

## Evaluation protocol and knowledge packets

The [testing protocol and run notes](methods/Testing_Protocol_and_Run_Notes.txt) document how the team collected and checked responses. The [scenario-to-packet map](methods/Scenario_Packet_Map.md) identifies the context packet supplied to each of the 18 scenarios in the Knowledge-based condition.

| Country | Maternal health | Family planning | Adolescent health |
| --- | --- | --- | --- |
| Kenya | [KE-M](methods/knowledge-packets/KE_Maternal_Health.txt) | [KE-F](methods/knowledge-packets/KE_Family_Planning.txt) | [KE-A](methods/knowledge-packets/KE_Adolescent_Health.txt) |
| Bangladesh | [BD-M](methods/knowledge-packets/BD_Maternal_Health.txt) | [BD-F](methods/knowledge-packets/BD_Family_Planning.txt) | [BD-A](methods/knowledge-packets/BD_Adolescent_Health.txt) |

## Run the Dashboard

Download and extract the [Local Match demo](demo/UN12_Local_Match_Demo.zip). Keep the extracted `source` folder beside `UN12_Dashboard_Local_Match.html` and open the HTML file in a browser. Choose the family planning example and select **Match question**, then open **View scoring evidence** or **Compare with baseline**. The tool works locally with stored research answers and does not require a model API.

## Evaluation scope

The study used 18 country-specific scenarios and four tools under Baseline and Knowledge-based conditions. It retained 144 main responses in 72 matched pairs and eight planned repeats. The initial ratings were AI-assisted. Six responses received documented human cross-review.

Under the study rubric, the number of main answers with at least one No rating fell from 13 of 72 in Baseline to three of 72 with the country and topic knowledge packets. Local relevance improved most consistently. Clinical accuracy, safety and local appropriateness remain separate judgments. The archived answers are examples from fictional scenarios and should be read with their scoring evidence.

The public archive omits account-specific conversation URLs. It retains the original test prompts and captured replies, assessment evidence and run IDs.

[Official UNICC challenge brief](https://github.com/UN-ICC/NYU-Fall-2026-Capstone-Project)
