# PETAL

**Participatory Evaluation Tool for Analysis from an early Lifestage**

PETAL is a Streamlit workspace for **participatory, qualitative sustainability assessment** of early-stage products, materials and technologies. It brings scope, stakeholder input, environmental/social/economic factors, evidence gaps and design trade-offs into one assessment.

PETAL is intended mainly for **TRL 1–5**. Its results are **indicative, not conclusive**; qualitative scores are aids to discussion, not measured life-cycle impacts or proof of sustainability.

## Run locally

Requires Python **3.10 or later**.

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run streamlit_app.py
```

Open the local address shown by Streamlit (typically `http://localhost:8501`). No account or database is required. Projects remain in your **current Streamlit session** until exported.

## How the interface works

Use the **left sidebar** as the main navigation rail. On desktop it opens by default and is styled as a permanent workspace menu, grouped into **Define → Assess → Explore** with the current page highlighted. At the bottom of each page, use the previous/next buttons to follow the recommended order. There are no numbered radio-button menus.

**About & contact** appears below the workflow and is accessible **without creating a project**. It is a separate information page, not an additional assessment step.

| Page | What to do |
| --- | --- |
| **Readiness & team** | Select the Technology Readiness Level; identify actors to involve. |
| **Scope & lifecycle** | Describe the reference product and functional unit; edit the lifecycle table. |
| **Choose factors** | Select exactly **three environmental, three social and three economic** factors. |
| **Assess stages** | Choose a lifecycle stage and sustainability dimension, then score and document evidence status for each factor. |
| **Insights & export** | Use the **Overview**, **Knowledge gaps**, **Scenarios** and **Export** tabs. |

### About & contact

The **About & contact** page explains why PETAL was developed and introduces its two developers, **Lise Vermeersch** and **Arjen Van de Walle**. Visitors can contact either developer about feedback, questions or guided workshops using their LinkedIn profile links:

- [Lise Vermeersch on LinkedIn](https://www.linkedin.com/in/lise-vermeersch-00b718174/)
- [Arjen Van de Walle on LinkedIn](https://www.linkedin.com/in/arjen-van-de-walle-a49950195/)

These buttons open the relevant LinkedIn profile, where users can message them if their LinkedIn permissions allow it. PETAL **does not collect or send messages itself** and requires no messaging backend, credentials or email addresses.

### Defining the lifecycle

The lifecycle editor starts with **four editable example stages**. Edit the **Stage**, **Order** or **Will change?** columns. Add rows directly, or use **Add a standard lifecycle stage** to choose from the built-in stage library. Remove rows using the table editor. The intended maximum is **seven stages**. Changes in the editor are applied automatically; no separate save button is needed.

Mark stages **Will change?** when they are expected to be affected by the innovation. If at least one stage is marked, only marked stages are scored. If none is marked, all selected lifecycle stages are scored. Stages and evidence from existing full project JSON exports can be loaded and edited.

### Factors and scoring

Choose three factors per pillar in **Choose factors**. Built-in factor definitions provide context, including environmental impact-category metadata.

In **Assess stages**, select one lifecycle stage at a time, then switch between the **Environmental**, **Social** and **Economic** tabs. Each factor has an evidence status:

| Status | Meaning | Used in averages? |
| --- | --- | --- |
| Not assessed | No judgment recorded yet | No |
| Scored | A 1–5 qualitative comparison is recorded | Yes |
| I don't know | An explicit knowledge gap | No |
| To research | Evidence or a follow-up task is needed | No |

**Score guide:** 1 = measurably worse, 2 = possibly worse, **3 = equal to the reference**, 4 = possibly better, 5 = measurably better. Scores are *relative to a reference product*; 3 does not imply absolute sustainability.

### Interpreting insights

**Overview** contains the three-petal plot, dimension summaries and bar plots by factor or lifecycle stage. The **petal length** represents the qualitative mean relative to the dotted reference ring at 3, and the grey marker indicates the petal tip more clearly. Petal colors identify the *dimension*, not its performance. Bar plots use red for lower scores, orange around the reference and green for higher scores. **Missing scores are excluded from means**, potentially changing apparent hotspot rankings.

**Knowledge gaps** lists explicit unknown/research-needed factor–stage cells and shows the fraction of assessed stages containing at least one flag. This percentage measures **presence of flagged gaps**, not uncertainty severity, statistical confidence or sustainability risk.

**Scenarios** lets you adjust scores for a selected lifecycle stage without changing the original assessment. Changes can span multiple stages. The overlay shows the **original as an outline** and the **scenario as translucent fill**; the dimension colors stay fixed. Use **Reset this stage** or **Reset all scenarios** to discard overrides. Record trade-off notes beneath the comparison.

**Export** offers three files:

- **Project JSON:** the full, re-importable assessment (including selected factors, stage scores, flags, assumptions, notes and scenarios). This is also available in the sidebar.
- **Results JSON:** an analysis-oriented snapshot with coverage, averages and active factor–stage cells. **Not** the re-import format.
- **Markdown report:** a readable record for research documentation and meetings.

Use the Plotly toolbar to export charts. **Export → Figure export quality** offers high-resolution PNG or vector SVG for petal figures. Export your project before closing the session: PETAL does not automatically store it on a server.



## Landing page

The landing page now combines project creation with methodological guidance. It includes:

- a **new assessment** panel
- an **import/open assessment** panel
- a short explanation of **what PETAL helps teams do**
- the **sustainable design paradox** figure
- a concise summary of **scope, limits and workflow steps**

This restores the original sense of orientation while keeping the interface cleaner than a text-heavy dashboard.
## Visual design and the PETAL logo

This version uses the **actual colors in the supplied PETAL logo**:

| Color | Hex | Use |
| --- | --- | --- |
| Charcoal | `#2C2726` | Text, reference scores and baseline comparisons |
| Green | `#24BB7A` | Environmental dimension, improvements and primary actions |
| Red | `#D6463C` | Social dimension, worse-than-reference scores |
| Orange | `#F28500` | Economic dimension, near-reference scores and flagged-gap indicator |

**Important:** A red social petal or orange economic petal is **not** an adverse score; the petal colors identify dimensions. The qualitative bar-plot score colors have a different, explicitly performance-based role.

The official **`assets/petal_logo.svg`** is displayed directly on the landing page and in the sidebar. No substitute flower icon or cropped image is used. The scoping guide PDF and example project JSON are optional and were not included in the original upload. If available, place them under `assets/scopingexercise.pdf` and `assets/recyclable_windmill_blades.json`.

## Project structure

```text
PETAL_redesigned/
├── streamlit_app.py
├── requirements.txt
├── README.md
├── .streamlit/
│   └── config.toml
└── assets/
    └── petal_logo.svg       # official logo used by the app
```

## Scientific limitations

PETAL supports early scoping, explicit reasoning, stakeholder exchange and identification of knowledge gaps. It does **not** replace LCA, S-LCA or economic modelling. Factors are chosen for relevance, means are equal-weighted summaries of ordinal scores and interpretations depend on boundary choices, stakeholder perspectives and incomplete evidence. The tool is particularly useful when these uncertainties should be discussed rather than hidden.

## Dependencies

Streamlit, pandas, Plotly and NumPy are used directly by the app. `matplotlib` and `starlette` have also been retained in `requirements.txt` for compatibility with the earlier environment, although the current PETAL script does not import them directly. The interface uses native Streamlit widgets and a small shared CSS theme; it does not require a JavaScript frontend build.
