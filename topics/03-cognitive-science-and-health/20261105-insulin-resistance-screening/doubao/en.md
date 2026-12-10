[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# Identifying Insulin Resistance with Normoglycemia: Hyperuricemia, Missed Risk, and Screening Strategies

**From Compensatory Hyperinsulinemia and Bidirectional Urate Mechanisms to Risk-Stratified Screening**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-06 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

Routine checkups rely on fasting plasma glucose to judge glucose metabolism, yet normal glucose does not guarantee metabolic health. Before type 2 diabetes develops, a compensatory stage centered on insulin resistance often allows heightened insulin secretion to keep fasting glucose within the reference range, so glucose testing alone misses this window. Using literature review and secondary analysis, this paper examines how to identify insulin resistance under normoglycemia and offers no individual clinical advice. It compares measurement methods, contrasting the reference hyperinsulinemic-euglycemic clamp with scalable surrogates including HOMA-IR, fasting insulin, the triglyceride-to-HDL ratio and the triglyceride-glucose index across population cut points. It then analyzes missed-detection mechanisms and the hyperuricemia link: cohort studies show serum urate positively associated with HOMA-IR, and cross-lagged analysis of a Chinese cohort of 8,543 participants suggests urate may precede insulin resistance. Mechanistically, hyperinsulinemia promotes renal urate reabsorption via AKT phosphorylation of URAT1, while elevated urate suppresses endothelial nitric oxide and induces oxidative stress in a bidirectional loop. Although the U.S. Diabetes Prevention Program showed intensive lifestyle intervention reducing diabetes incidence by 58% and metformin by 31%, over half of individuals with prediabetes never progress, and labeling, false positives and overdiagnosis impose real costs. Probabilistic reasoning demonstrates that positive results in low-prevalence populations carry limited posterior probability, supporting risk-stratified screening in high-risk groups with lifestyle intervention as the primary response.

---

## 1 Introduction

### 1.1 A Common Checkup Misconception

Many people interpret a normal fasting glucose as proof that the metabolic system has no problem and then lower their guard. Clinically, however, glucose is a relatively lagging signal. The development of type 2 diabetes usually passes through a long prediabetic stage in which the earliest abnormality is often not elevated glucose but a blunted response to insulin, namely insulin resistance. To keep glucose within the normal range, the pancreas compensates by secreting more insulin, and for a considerable time fasting glucose remains within the reference interval; glucose testing alone cannot detect this process.

### 1.2 Why the Problem Matters

This stage deserves attention because it is the best window for intervention. Insulin resistance is intertwined with obesity, fatty liver, hypertension, dyslipidemia, hyperuricemia and cardiovascular risk. If identified and treated while glucose is still normal, diabetes and its complications may be delayed or even avoided. On the other hand, excessive screening brings false positives, anxiety and overdiagnosis, and some studies note that more than half of people classified as having prediabetes never develop diabetes in their lifetime. How to balance early detection against avoiding excess is the central tension addressed here.

### 1.3 Hyperuricemia as a Clue

This paper pays particular attention to hyperuricemia, an easily obtained clue. Urate and insulin resistance are robustly associated in epidemiology, and mechanistic studies reveal a bidirectional interaction; serum urate may serve as an auxiliary signal for identifying risk. Understanding this link helps improve risk stratification without adding complex tests.

### 1.4 Global and National Burden

Diabetes has become a major global public health challenge, with a growing number of patients, the vast majority having type 2 diabetes for which insulin resistance is the common pathological basis. The burden in China is especially prominent, with media reports citing about 233 million patients, roughly one in six people, and faster growth of new cases among the young. At the same time, the populations with prediabetes and hyperuricemia are large and, without intervention, constitute a large reserve of future diabetes and cardiovascular disease.

### 1.5 Historical Controversy over Screening

Screening is not inherently beneficial, and modern epidemiology has shifted from the view that early detection is always good to requiring demonstrated net benefit. For prediabetes the controversy centers on whether diagnostic cut points are too low, whether labeling causes overdiagnosis, and whether interventions truly improve hard endpoints. This paper presents both supporting and opposing evidence rather than a one-sided narrative.

### 1.6 Historical Evolution of Screening Concepts

The modern understanding of screening has evolved from assuming early detection is always beneficial to requiring demonstrated net benefit. Early prevention thinking emphasized finding disease as early as possible, but the development of evidence-based medicine and overdiagnosis research showed that early detection can also bring harm, especially when the natural history is uncertain, cut points are low or follow-up intervention is limited. For prediabetes this shift is particularly evident, with the controversy centering on whether the diagnostic category is too broad and whether labeling medicalizes a risk state.

### 1.7 Positioning of Evidence in This Paper

The paper distinguishes evidence strength according to study design: randomized trials for intervention effects, prospective cohorts for natural history and prediction, cross-sectional studies for association, and mechanistic experiments for explanation. All external figures are anchored to verifiable sources and labeled with population and time, without re-estimating or combining heterogeneous studies. No primary data were collected, and illustrative probability calculations are explicitly labeled as demonstrations rather than real individual results.

### 1.8 No Individual Clinical Advice

The paper is oriented to public health and process design rather than individuals, and it explicitly offers no individual diagnosis or treatment advice. Specific results should be interpreted by clinicians using the full history, examination and repeat measurement, and readers should consult current guidelines because medical evidence updates continuously.

### 1.9 Questions and Method

The core questions are how to identify insulin resistance in people with normal fasting glucose, how to assess the significance of hyperuricemia, and how to design a screening strategy with reasonable net benefit. The method is literature review and secondary analysis based on verifiable cohorts, trials and guidelines, without primary data collection and without individual clinical advice. The paper moves from concept and measurement to missed detection, the urate link and mechanism, then intervention and net benefit, and finally a decision framework combined with probabilistic reasoning and guidelines. Medical evidence updates quickly; the figures are anchored to verifiable published literature, and individual decisions should be made by clinicians using the full clinical history.

## 2 The Concept and Physiology of Insulin Resistance

### 2.1 Normal Action of Insulin

Insulin is a key hormone regulating energy metabolism, secreted by pancreatic beta cells. After a meal glucose rises, and insulin promotes glucose uptake by muscle and adipose tissue, suppresses hepatic glucose production, and stimulates the synthesis of glycogen, fat and protein, keeping glucose within a narrow range. Beyond lowering glucose, insulin also regulates lipid metabolism, urate excretion and vascular function, foreshadowing the multisystem connections discussed later.

### 2.2 Beyond Glucose Lowering

Insulin is not merely a glucose-lowering hormone. It also regulates lipid synthesis and storage, protein metabolism, urate and sodium excretion in the kidney, and vascular function. This multisystem action foreshadows the later connections: when insulin resistance brings compensatory hyperinsulinemia, the effects on renal urate and sodium transporters help explain hyperuricemia and hypertension, while vascular effects connect to cardiovascular risk. Understanding the full scope of insulin action is necessary for grasping why resistance is a multisystem rather than glucose-only problem.

### 2.3 How Insulin Keeps Glucose Stable

After a meal glucose rises, and insulin promotes glucose uptake by muscle and adipose tissue, suppresses hepatic glucose production, and stimulates glycogen, fat and protein synthesis, keeping glucose within a narrow range. This coordinated action is the baseline against which resistance is understood.

### 2.4 What Is Insulin Resistance

Insulin resistance denotes a diminished response of target tissues to a normal concentration of insulin, so that the biological effect per unit of insulin declines. To overcome this defect, beta cells increase secretion, producing hyperinsulinemia that compensates to maintain glucose. Only when resistance worsens and beta cells can no longer secrete enough insulin does glucose begin to rise, first postprandially and then in the fasting state. Hyperinsulinemia and resistance therefore exist before glucose becomes abnormal.

### 2.5 Sites of Resistance

Resistance is not uniform and can be divided into hepatic and peripheral (muscle, adipose) resistance. Hepatic resistance appears as a reduced ability of insulin to suppress hepatic glucose output and is closely related to fasting glucose and urate metabolism; peripheral resistance appears as reduced muscle glucose uptake and is more related to postprandial glucose. Longitudinal studies find peripheral resistance plays a larger mediating role in the pathway from urate to hypertension.

### 2.6 The Continuum from Resistance to Disease

Insulin resistance is a continuum rather than a binary state, linking obesity, fatty liver, dyslipidemia, hypertension, hyperuricemia and diabetes into one metabolic chain. This continuity helps explain why the choice of cut points is somewhat arbitrary and why screening should focus on overall risk rather than a single marker.

### 2.7 Stages of the Natural History

Expanding the course, several stages can be distinguished. In the first, early resistance, the response of the periphery and liver weakens, but beta cells fully compensate through increased secretion, and glucose including postprandial glucose stays normal; the only clues are hyperinsulinemia and related metabolic factors. In the second, decompensation begins, and beta cells can no longer fully cover the postprandial load, producing postprandial glucose or impaired glucose tolerance while fasting glucose often remains normal. In the third, overt diabetes, secretory capacity declines further and fasting glucose also rises. This paper focuses on the first and second stages, where resistance already exists and intervention is most valuable.

### 2.8 Reversibility Between Stages

The early stages have strong reversibility. Lifestyle intervention and weight loss can improve sensitivity and reduce hyperinsulinemia, returning individuals from abnormality to normal, which is precisely the value of early identification. As the course advances and beta-cell function is substantially damaged, reversibility declines and intervention shifts more toward control than reversal. Understanding this window of reversibility helps explain why screening and intervention should occur early and preferentially target high-risk groups.

### 2.9 Why the Window of Reversibility Matters

The early stages have strong reversibility, and lifestyle intervention can improve sensitivity and reduce hyperinsulinemia, returning individuals to normal. As beta-cell function is substantially damaged, reversibility declines and intervention shifts toward control rather than reversal, which is why early identification in high-risk groups is valuable.

### 2.10 Meaning of Compensatory Signals

The value of hyperinsulinemia as a compensatory signal is that it can expose problems early while glucose is normal, providing an intervention basis during the most reversible stage. Indicators such as fasting insulin and HOMA capture this signal, and understanding its nature as compensation rather than disease endpoint allows correct interpretation, neither ignoring the warning nor directly equating compensatory abnormality with diabetes. Compensation is a reversible functional state rather than diabetes already occurring, and treating it as a warning requiring action is more accurate than seeing it as established disease.

### 2.11 Molecular Detail of the Insulin Signaling Pathway

Insulin binds to its receptor, which autophosphorylates and activates insulin receptor substrate (IRS) proteins, initiating two main pathways. The PI3K-AKT pathway handles glucose transport, glycogen synthesis and metabolic regulation, while the MAPK pathway is more involved in growth and gene expression. Activated AKT prompts the glucose transporter GLUT4 to move from intracellular vesicles to the cell membrane, taking glucose into muscle and fat cells. In resistance this IRS-PI3K-AKT signaling weakens, GLUT4 translocation decreases and glucose uptake falls.

### 2.12 Selective Resistance and Signal Divergence

An important concept is that resistance does not weaken all actions of insulin equally. The metabolic pathway (PI3K-AKT) is often impaired first, while growth- and inflammation-related pathways are relatively preserved, so hyperinsulinemia may still promote proliferation and inflammation even as its glucose-lowering effect weakens.

### 2.13 Measurement Focus of the Two Resistance Types

Measurement indicators differ in their focus on the two resistance types. HOMA-IR based on the fasting state leans toward hepatic resistance, because fasting glucose is mainly determined by hepatic glucose output, while OGTT postprandial abnormalities reflect peripheral muscle resistance more. Understanding this correspondence helps explain why people with normal fasting indicators may still have peripheral resistance requiring dynamic confirmation, and also explains the physiological basis of differing indicator performance across studies.

### 2.14 Clinical Meaning of Signal Selectivity

The selectivity in which the metabolic pathway is impaired first while the growth pathway is relatively preserved means hyperinsulinemia may still promote cell proliferation and inflammation even as its glucose-lowering effect weakens, providing clues for understanding the association of high insulin with vascular remodeling and some tumor risks. Human evidence in this area is still accumulating and should not be over-extrapolated; the appropriate attitude is to treat it as an ongoing research question rather than an established conclusion.

### 2.15 Endocrine Role of Adipose Tissue

Adipose tissue is not merely an energy store but an active endocrine organ. Enlarged adipocytes release free fatty acids and adipokines, some pro-inflammatory and pro-resistance, while adiponectin enhances insulin sensitivity and is often reduced in obesity. Adipose tissue also secretes tumor necrosis factor alpha and interleukin 6, creating chronic low-grade inflammation that interferes with insulin signaling.

### 2.16 Lipotoxicity and Ectopic Fat Deposition

When fat storage capacity is saturated, excess lipids accumulate in non-adipose tissues such as liver, muscle and pancreas, producing lipotoxicity. Hepatic triglyceride accumulation is closely linked to fatty liver and hepatic resistance; intramuscular lipid intermediates interfere with IRS signaling; pancreatic lipid deposition affects beta-cell function.

### 2.17 Specific Sites of Ectopic Fat

Ectopic fat deposition has distinct effects by site. Hepatic triglyceride accumulation is closely linked to fatty liver and hepatic resistance, and the liver becomes a source of excess glucose and lipids; intramuscular lipid intermediates interfere with IRS signaling and reduce glucose uptake; pancreatic lipid deposition affects beta-cell function. These sites together explain why insulin resistance is a whole-body phenomenon rather than a single-organ problem, and why weight loss improves multiple components simultaneously.

### 2.18 The Role of Free Fatty Acids

Free fatty acids are a central mediator of lipotoxicity. When adipose storage capacity is saturated, elevated circulating free fatty acids enter the liver and muscle, accumulating as lipid intermediates that interfere with insulin signaling and increasing hepatic glucose output. This connects obesity, adipose tissue and hepatic and peripheral resistance in one mechanism, and reducing free fatty acid burden through weight loss and diet is a key route to improving sensitivity.

### 2.19 Inflammation, Oxidative Stress and Gut Microbiota

Chronic low-grade inflammation, macrophage infiltration and oxidative stress associated with obesity are important drivers of resistance. The gut microbiota also participates by affecting energy harvest, short-chain fatty acid production, bile acid metabolism and endotoxin entry, and dysbiosis is associated with obesity and resistance.

### 2.20 Obesity Types and Their Relationship to Resistance

Not all obesity is equally pathogenic. Fat distribution predicts resistance better than total body weight, and visceral and central obesity are markedly more harmful than subcutaneous fat because visceral fat more readily produces free fatty acids and inflammatory factors and influences the liver directly through the portal vein. This explains why waist circumference often reflects risk better than BMI and why both metabolically healthy obesity and normal-weight metabolic abnormality exist, suggesting screening should examine fat distribution and metabolic markers together.

### 2.21 The Adipokine Regulatory Network

The adipokines secreted by adipose tissue form a regulatory network. Adiponectin enhances sensitivity, is anti-inflammatory and protects vessels, and declines with obesity and increased visceral fat; leptin regulates appetite and energy, with leptin resistance common in obesity; multiple pro-inflammatory factors rise as fat cells enlarge. The imbalance of these factors connects obesity, chronic inflammation and insulin resistance.

### 2.22 Balancing the Adipokines

The adipokine network matters because its imbalance connects obesity, inflammation and resistance. Adiponectin enhances sensitivity and is anti-inflammatory, leptin regulates appetite with leptin resistance common in obesity, and pro-inflammatory factors rise as fat cells enlarge. Restoring a healthier balance through weight loss and exercise is one mechanism by which lifestyle improves insulin sensitivity.

### 2.23 Why Visceral Fat Is More Harmful

The greater harm of visceral and central obesity comes from its anatomical and metabolic features. Visceral fat more readily produces free fatty acids and inflammatory factors, and its venous blood influences the liver directly through the portal vein, strongly affecting hepatic glucose output and lipid synthesis. This explains why waist circumference often predicts risk better than BMI and why both metabolically healthy obesity and normal-weight metabolic abnormality exist, supporting combined assessment of fat distribution and metabolic markers.

### 2.24 Mechanism of Chronic Low-Grade Inflammation

Macrophage infiltration and the release of inflammatory factors in obese adipose tissue create chronic low-grade inflammation. Inflammatory signaling interferes with IRS tyrosine phosphorylation through kinase pathways, weakening insulin signaling and directly linking obesity, inflammation and resistance. Unlike acute infection, this is a long-term, low-level metabolic inflammation. Oxidative stress and inflammation reinforce each other, with excess reactive oxygen damaging the endothelium, reducing nitric oxide and interfering with insulin signaling and beta-cell function.

### 2.25 Detailed Role of the Gut Microbiota

The gut microbiota affects sensitivity through several routes. Its structure influences energy harvest and short-chain fatty acid production, which regulates gut hormones and inflammation; dysbiosis can increase gut barrier permeability, letting bacterial components enter the blood and triggering metabolic endotoxemia and chronic inflammation; the microbiota also participates in bile acid metabolism, indirectly affecting the liver. These mechanisms connect diet, microbiota and resistance, though human causal evidence is still accumulating.

### 2.26 How Measurement Technology Advanced Understanding

After the clamp was established in 1979, insulin resistance could for the first time be quantified precisely, and homeostatic models such as HOMA then made large-scale, low-cost assessment possible, while the metabolic syndrome concept integrated scattered clinical findings into a unified framework. The later naming change from NAFLD to MAFLD and the understanding of adipose endocrinology and gut microbiota have continued to expand knowledge, with measurement techniques and conceptual frameworks advancing together.

### 2.27 Inflammation and Oxidative Stress Reinforce Each Other

Obesity-related inflammation and oxidative stress reinforce each other, with excess reactive oxygen damaging the endothelium, reducing nitric oxide and interfering with insulin signaling and beta-cell function. This connects the adipose, vascular and metabolic mechanisms in one pathway and helps explain why insulin resistance is a systemic rather than localized condition.

### 2.28 Conceptual Frameworks and Measurement Together

The development of homeostatic models made large-scale, low-cost assessment possible, while the metabolic syndrome concept integrated scattered clinical findings into a unified framework. The later naming change from NAFLD to MAFLD and the understanding of adipose endocrinology and gut microbiota have continued to expand knowledge, with measurement techniques and conceptual frameworks advancing together rather than in isolation.

## 3 Measurement: Gold Standard and Surrogates

### 3.1 Reference Gold Standard: The Hyperinsulinemic-Euglycemic Clamp

Proposed by DeFronzo and colleagues in 1979, the clamp is the reference gold standard for measuring peripheral insulin sensitivity. Insulin is infused at a constant rate to suppress hepatic glucose production while glucose is infused and frequently measured to keep glucose in the normal range; the higher the glucose required, the more sensitive the tissues. Precise but complex, invasive, time-consuming and costly, it is used mainly in research and is unsuitable for routine checkups or large-scale screening (Endotext, 2024; StatPearls Publishing, 2024).

### 3.2 Fasting Surrogate: HOMA-IR

The homeostatic model index HOMA-IR requires only fasting glucose and fasting insulin, calculated as fasting glucose (mmol/L) times fasting insulin (mU/L) divided by 22.5. Simple and reproducible, it is the most widely used surrogate in large-scale epidemiology and clinical practice, with a value around 1 in normal adults. Its limitations are that it mainly reflects the fasting state and hepatic resistance, and insulin assays vary across laboratories (PubMed Central, 2015b).

### 3.3 QUICKI and Fasting Insulin

The quantitative insulin sensitivity check index QUICKI is based on the logarithms of fasting glucose and insulin and is among the best-validated simple indicators alongside HOMA. Fasting insulin itself can provide an early warning while glucose is normal, but it is likewise affected by assay standardization.

### 3.4 Lipid and Composite Indicators

Indicators not requiring insulin measurement include the triglyceride-to-HDL cholesterol ratio (TG/HDL-C), the triglyceride-glucose index (TyG) and its BMI-combined form TyG-BMI, METS-IR and the atherogenic index AIP. TyG requires only routine lipids and glucose, is low in cost and suitable for resource-limited settings, and multicenter cohorts show independent predictive value for prediabetes.

### 3.5 Dynamic Tests: OGTT and Insulin Release

The oral glucose tolerance test combined with insulin release observes the dynamic response of glucose and insulin after a glucose load and can reveal postprandial hyperinsulinemia and impaired glucose tolerance concealed by the fasting state, an important clinical tool for identifying normal-glucose but resistant individuals, though it is time-consuming and inconvenient at scale.

### 3.6 Practical Use of Composite Indicators

Composite indicators have practical value in resource-limited settings because they require only routine glucose and lipids without insulin detection, lowering cost and technical barriers. TyG reflects hepatic and fasting metabolism more, while BMI-combined forms add body fat information, and performance differs across populations with clear sex differences. Their main role is large-scale stratification rather than precise diagnosis, and positive or suspicious results should be confirmed by more specific tests.

### 3.7 Limitations and Applicability of OGTT

The OGTT is valuable for revealing postprandial abnormalities but has practical limitations. It is time-consuming, requires several hours of fasting and repeated blood draws, and glucose tolerance is affected by recent diet, drugs and acute illness, with relatively poor repeatability. It is therefore better used as a confirmation test in clinically suspected or high-risk individuals rather than a universal screening tool. Combined with insulin release, it can observe both glucose and insulin response and is particularly important for identifying normal-glucose but resistant individuals.

### 3.8 Trade-off in Method Choice

Methods trade off precision, cost, convenience and generalizability: the clamp for research, HOMA-IR or TyG for large-scale screening, and OGTT for clinically suspected cases. No single indicator fits every setting, and the choice should follow the purpose and resources.

### 3.9 Advantages and Misuse of HOMA

HOMA is widely used because it requires only one fasting blood draw, is simple to calculate, suits large samples and long-term follow-up, and has reasonable correlation with clamp results. Common misuses also need noting: applying group cut points directly to individual diagnosis, ignoring laboratory differences in insulin assays, and using it to accurately assess resistance after glucose is clearly elevated. HOMA is better suited as a screening and stratification tool than a precise individual diagnostic basis, and understanding its positioning allows correct use.

### 3.10 Real Challenges of Assay Standardization

Insulin measurements vary considerably across methods, reagents and laboratories, directly affecting the comparability of indicators such as HOMA and constituting the main practical challenge in surrogate application. Standardizing fasting time, unifying detection methods and labeling units and HOMA versions are basic quality controls for reducing error. For group studies unified standards are especially important, while for individual judgment clinical presentation rather than a single laboratory value should be combined.

### 3.11 Why the Gold Standard Is Not Used Routinely

The clamp is unsuitable for routine use because it is complex, invasive, time-consuming and costly, requiring specialized equipment and several hours of operation. This is precisely why surrogates are needed for large-scale screening, even though they are estimates rather than direct measurements.

### 3.12 Common Limitations of Surrogates

HOMA, QUICKI and TyG are essentially estimates of the true sensitivity measured by the clamp, all with measurement error and scope, performing well in group studies but requiring caution when used for individual decisions; cut points of surrogates should not be treated as absolute diagnosis. The boundary of cut-point extrapolation is constrained by sample representativeness, and cut points based on specific regions, ages or sexes may be inaccurate when applied to other populations.

### 3.13 Clamp Operation and Interpretation

During a clamp insulin is usually infused at a fixed rate to create a stable hyperinsulinemic environment that suppresses hepatic glucose output, while glucose is infused and measured every 5 to 10 minutes to maintain glucose around 5.0 mmol/L. Once steady state is reached, the glucose infusion rate represents peripheral glucose uptake at that insulin level, with higher rates indicating greater sensitivity, and isotope tracers can distinguish hepatic from peripheral contributions. Its directness and reproducibility are offset by the need for specialized equipment, several hours of operation and venous access.

### 3.14 Distinguishing HOMA Versions

HOMA1 and HOMA2 cut points cannot be mixed. HOMA1 is the widely used linear simplified formula, while HOMA2, based on a computer model, corrects for nonlinearity and glucose ranges and can estimate resistance and beta-cell function separately. Cut points must be labeled with the version, for example HOMA1-IR and HOMA2-IR thresholds differ in pediatric studies.

### 3.15 Interpreting Fasting Insulin Correctly

Elevated fasting insulin is a direct sign of compensatory hypersecretion and is particularly meaningful when glucose is normal, but interpretation requires care. Units matter, with mU/L and pmol/L both common at roughly 1 mU/L to 6 pmol/L, and unit errors cause serious misjudgment. A single elevated result is affected by blood collection conditions and recent state, and normal fasting insulin does not fully exclude resistance dominated by postprandial abnormalities.

### 3.16 Avoiding Unit and Version Errors

HOMA1 and HOMA2 cut points cannot be mixed, and insulin units such as mU/L and pmol/L must be labeled correctly. Unit errors and version confusion cause serious misjudgment, which is why cut points should always be labeled with the version and detection method rather than treated as universal numbers.

### 3.17 Formulas of Composite Indicators

TyG is calculated as half the natural logarithm of the product of fasting triglycerides and fasting glucose, both in mg/dL; AIP is the logarithm of the triglyceride-to-HDL ratio; TyG-BMI simply multiplies TyG by BMI; and METS-IR combines fasting glucose, triglycerides, HDL and BMI. TyG-type indicators reflect hepatic and fasting metabolism more, while BMI-combined indicators add body fat information, with performance differing across populations and showing clear sex differences.

### 3.18 ROC and AUC in Practice

The ROC curve visually presents the trade-off between sensitivity and false-positive rate across cut points, and AUC measures overall discrimination, with 0.5 equivalent to random judgment and values near 1 indicating good discrimination. AUC reflects overall performance but does not identify a specific cut point, which still requires the costs of missed diagnosis and misclassification and population prevalence. The optimal cut point is commonly located where the Youden index (sensitivity plus specificity minus 1) is maximal.

### 3.19 The Minimal Model and Intravenous Tests

Alongside the clamp, Bergman’s minimal model is another classic precise method, using a frequently sampled intravenous glucose tolerance test and a mathematical model to estimate insulin sensitivity and glucose effectiveness simultaneously. Precise but likewise complex and invasive, it is used mainly in research, and dynamic tests are valuable when both insulin secretion and action must be assessed.

### 3.20 Interpreting AUC and the Youden Index

AUC measures overall discrimination but does not identify a specific cut point, which still requires the costs of missed diagnosis and misclassification and population prevalence. The optimal cut point is commonly located where the Youden index, sensitivity plus specificity minus one, is maximal. Understanding these tools helps avoid treating AUC as a substitute for choosing a practical threshold.

## 4 The Missed-Detection Mechanism with Normal Glucose

### 4.1 The Masking Effect of the Fasting State

The root cause of missed detection is the low insulin demand in the fasting state. Overnight, both healthy people and those with early resistance need only a small amount of insulin to maintain fasting glucose, and compensatory hypersecretion is enough to conceal the defect, letting fasting glucose pass. Public health communication calls this hidden hyperglycemia, with its core being resistance or delayed secretion.

### 4.2 The Problem Appears Only After Meals

After a meal glucose rises rapidly, and a sluggish insulin system cannot respond in time, so postprandial glucose and insulin become abnormal. Testing only fasting glucose therefore misses people whose abnormalities are mainly postprandial, and an OGTT is needed to observe the response after a glucose load. In reported cases a young person’s fasting glucose appeared normal, but an OGTT with insulin release revealed markedly elevated insulin and confirmed insulin resistance.

### 4.3 Limitations of a Single Marker

Missed detection also arises from biological and assay variation. Glucose and insulin fluctuate across time and laboratories, and a single cut point cannot classify stably; the populations identified by different indicators (fasting glucose, postprandial glucose, HbA1c) do not fully overlap, and the China CDC study of 142,000 people found that diagnostic criteria significantly affect identification of high-risk groups.

### 4.4 Two-Way Risk of Missed Detection and Excess

Missed detection loses the intervention window, but expanding testing and lowering cut points label more people and bring overdiagnosis. The ideal strategy is not indiscriminate addition of tests but first stratifying risk and then adding more sensitive tests for high-risk groups. This is the practical convergence point of the two opposing risks: rather than choosing between testing everything and testing nothing, the prior risk determines whether more sensitive testing is worthwhile, which is the core logic later formalized by Bayesian reasoning.

### 4.5 Practical Implications of the Missed-Detection Mechanism

Understanding missed detection has direct practical implications. First, a normal fasting glucose result should not be treated as a complete exclusion of metabolic problems, especially in people with central obesity, fatty liver, hyperuricemia or family history. Second, dynamic tests are particularly valuable when clinical suspicion is high but fasting indicators are normal, because they can reveal postprandial hyperinsulinemia. Third, improving identification should rely on overall risk clustering rather than lowering a single cut point, which helps avoid trading missed detection for overdiagnosis.

### 4.6 Strengths and Limitations of HbA1c

HbA1c reflects average glucose over about 2 to 3 months, requires no fasting and is convenient for screening and diagnosis. However, results may be distorted in anemia, hemoglobin abnormalities, pregnancy or chronic kidney disease, and racial differences exist, with some populations showing systematically higher glycated values without correspondingly high glucose. It is likewise an average glucose marker that cannot directly reflect insulin resistance and may remain normal in the normal-glucose compensatory stage.

### 4.7 Biological Variation Before Testing

Glucose and insulin are affected by recent diet, exercise, sleep, stress, alcohol, drugs and collection time, and circadian rhythms such as the dawn phenomenon alter fasting values. A single, single-marker borderline result therefore has inherent instability, and standards require consistent fasting, stable recent living conditions and repeat measurement of suspicious results.

### 4.8 Who Is Most Easily Missed

Several groups are particularly easily missed by fasting glucose: those with postprandial abnormalities and peripheral resistance who are completely normal in the fasting state; those in early compensatory resistance with strong beta-cell function; and normal-weight people with central obesity, or those with fatty liver and hyperuricemia but normal glucose. Clues that prompt further assessment include high-normal fasting glucose, central obesity, fatty liver, hyperuricemia, acanthosis nigricans, family history, gestational diabetes history, hypertension and dyslipidemia, which carry limited meaning alone but substantially raise prior risk when clustered.

## 5 Epidemiological Association Between Hyperuricemia and Insulin Resistance

### 5.1 Stable Cross-Sectional Association

Studies consistently show serum urate positively associated with insulin resistance. In non-diabetic subjects, higher urate meant higher HOMA-IR, with an adjusted regression coefficient beta of 0.21 (95% CI 0.17 to 0.25), and HOMA-IR rose markedly once urate exceeded about 400 micromol/L (about 6.7 mg/dL), suggesting a threshold effect (PubMed Central, 2025b).

### 5.2 TyG and Urate

In the UK Biobank cohort, TyG as a marker of insulin resistance was significantly positively correlated with serum urate, with a correlation coefficient around 0.342, which persisted after adjustment.

### 5.3 Interpreting the Strength of Correlation

The correlation coefficient of about 0.342 between TyG and urate in UK Biobank is a moderate positive association, meaningful biologically and epidemiologically, but it also shows the two are not fully equivalent and remain influenced by other factors. Understanding the magnitude of correlation helps avoid treating urate or TyG as the sole substitute for resistance, and multiple indicators should be combined.

### 5.4 Practical Value of Local Evidence

Chinese checkup and multicenter cohort evidence has direct practical value because it is based on local metabolic characteristics and detection conditions. Studies show urate, TyG, lipid ratios and HOMA are robustly associated in routine checkup settings, supporting improved risk stratification using existing assays without adding complex tests. Combined with the characteristic that Chinese people develop central obesity and resistance at lower BMI, local cut points and evidence are more reliable than simply copying foreign standards.

### 5.5 Evidence in Children and Adolescents

In obese children and adolescents, elevated urate was positively correlated with insulin resistance and increased its risk, showing the association is not confined to adulthood but appears early in life against an obesity background.

### 5.6 Evidence in Chinese Checkup Populations

Studies in Chinese checkup populations likewise found that people with insulin resistance often had elevated urate, with TyG, lipid ratios and HOMA-IR significantly associated with urate, providing local evidence for using urate in routine checkups.

### 5.7 Longitudinal Cohold: Which Comes First

Cross-sectional association cannot answer causal direction. A longitudinal Chinese cohort of 8,543 adults followed for an average of 5.3 years used cross-lagged analysis and found that the path from baseline urate to follow-up resistance was significantly larger than the reverse (hepatic resistance beta 0.110 versus 0.017), suggesting urate may precede resistance; resistance partly mediated the effect of urate on later hypertension, with peripheral resistance mediating more (31.3%) than hepatic resistance (13.2%) (Cohort, 2017).

### 5.8 Sources and Excretion of Urate

Urate is the end product of purine metabolism, from dietary purines and endogenous nucleic acid breakdown. About two-thirds is excreted by the kidneys and the rest through the intestine and other routes. About 90% of hyperuricemia is related to insufficient excretion, which matters because insulin resistance raises urate by affecting renal tubular excretion rather than mainly increasing production.

### 5.9 Why Excretion Dominates Hyperuricemia

The fact that about 90% of hyperuricemia is related to insufficient excretion matters because insulin resistance raises urate mainly by affecting renal tubular excretion rather than increasing production. This explains why hyperinsulinemia and hyperuricemia are so tightly linked and why lifestyle intervention improving insulin sensitivity can also improve urate excretion. Understanding the balance between production and excretion helps correctly interpret hyperuricemia as a metabolic signal rather than simply a dietary purine problem.

### 5.10 Risk Marker or Independent Cause

A longstanding debate is whether urate is an independent cause or a risk marker for shared metabolic disturbance. Observational associations are robust but often weaken after adjustment, while mechanistic studies suggest possible direct effects. Its value as an easily measured comprehensive risk signal is clear, but whether it is an independent cause remains unresolved.

### 5.11 Dose Response and Threshold Features

Studies in non-diabetic people show not only association but a nonlinear dose response: at lower urate levels HOMA-IR rises relatively gently, while above about 400 micromol/L it accelerates markedly. This threshold means the relationship is not simply linear and the warning value is stronger in the high urate range, providing a basis for risk stratification.

### 5.12 Sex Differences

Multiple studies observe sex differences. The normal reference range and metabolism of urate are affected by sex hormones, and men and postmenopausal women usually have higher urate, while in multicenter cohorts the predictive performance of insulin resistance surrogates for prediabetes differs systematically between women and men, suggesting risk assessment and cut points should consider sex.

### 5.13 Accounting for Sex in Risk Assessment

Sex differences in urate metabolism and the predictive performance of surrogates suggest risk assessment and cut points should consider sex. Men and postmenopausal women usually have higher urate, while the performance of indicators such as TyG differs between women and men. This supports sex-specific validation rather than a single universal threshold.

### 5.14 Gout and Crystal Pathology

Once urate exceeds its solubility in blood, monosodium urate crystals can deposit in joints and trigger acute inflammatory gout, or form tophi in soft tissue and stones or urate nephropathy in the kidney. Crystal formation is affected by urate level, temperature and pH, and hyperuricemia does not equal gout, as many people remain asymptomatic for a long time. Whether to treat asymptomatic people should follow guidelines rather than relying on the laboratory value alone.

### 5.15 Clustering of Comorbidities

Hyperuricemia, insulin resistance, fatty liver, hypertension and dyslipidemia often cluster in the same person rather than being randomly distributed, and this clustering is itself an outward sign of shared pathological mechanisms. Finding one abnormality should therefore prompt active assessment of the other components, treating a single laboratory abnormality as a clue to overall metabolic risk rather than handling it in isolation.

### 5.16 Methodological Value of Longitudinal Evidence

Cross-lagged analysis is a powerful tool for judging the temporal direction of two correlated variables, comparing the paths from baseline A to follow-up B and from baseline B to follow-up A. The larger path from urate to resistance in the Chinese cohort of 8,543, combined with mediation analysis, supports temporal direction better than a cross-sectional design, but it remains observational evidence that cannot fully exclude confounding.

### 5.17 Interpreting Mediation Analysis

The mediation analysis in the Chinese cohort of 8,543 is informative because it quantifies how much of the effect of urate on later hypertension passes through insulin resistance, with peripheral resistance mediating more than hepatic resistance. This supports the pathway from urate through resistance to cardiovascular risk and helps distinguish the roles of the two resistance types, though as observational evidence it cannot fully exclude confounding.

## 6 Bidirectional Mechanism: How Urate and Insulin Interact

### 6.1 Hyperinsulinemia Promotes Urate Retention

In one direction, hyperinsulinemia reduces urate excretion. It promotes phosphorylation of URAT1 (SLC22A12) at threonine 408 through AKT, increasing its cell-surface abundance and urate transport activity and thus renal tubular reabsorption; SGK1 induced by high salt activates the same pathway. Reviews also note that hyperinsulinemia stimulates URAT1 and GLUT9 while reducing ABCG2, further decreasing urate excretion through IRS-dependent signaling (Journal of Clinical Investigation, 2025; PubMed Central, 2025c).

### 6.2 High Urate Damages Endothelium and Insulin Signaling

In the other direction, high urate inhibits endothelial nitric oxide synthase, lowers nitric oxide bioavailability, impairs endothelium-dependent vasodilation, promotes vascular smooth muscle proliferation and increases vascular stiffness. Nitric oxide is an important mediator of muscle glucose uptake, and its reduced bioavailability weakens insulin-mediated glucose uptake. High urate also induces oxidative stress and mitochondrial calcium overload, further interfering with insulin signaling.

### 6.3 Molecular Mechanism of Endothelial Damage

Urate inhibits endothelial nitric oxide synthase, lowers nitric oxide bioavailability, impairs endothelium-dependent vasodilation, promotes vascular smooth muscle proliferation and increases vascular stiffness. Nitric oxide is not only a vascular signal but also promotes muscle glucose uptake, and its reduction simultaneously weakens insulin action. Urate also interferes with insulin signaling through mitochondrial calcium overload and increased reactive oxygen, connecting endothelial function, oxidative stress and resistance in one pathway, the key mechanism for the urate-to-resistance direction.

### 6.4 Time Course from Compensation to Failure

Placing beta-cell changes on a timeline, early it successfully compensates resistance through increased secretion and glucose stays completely normal; with cumulative long-term high load, lipotoxicity and oxidative stress, beta-cell function gradually declines, first unable to cover postprandial load and later even fasting. This process may last many years with large individual differences, and those with strong compensatory capacity can remain in the normal-glucose stage for a long time, explaining the core observation that glucose appears late while the intervention window is in the earlier hyperinsulinemic stage.

### 6.5 Dual Biological Role of Urate

Urate shows seemingly contradictory roles. In the extracellular environment it has some antioxidant capacity, but once inside cells or in specific microenvironments it acts pro-oxidant and pro-inflammatory, inducing reactive oxygen species and activating inflammatory pathways. This extracellular antioxidant, intracellular pro-oxidant duality explains why urate is associated both with some protective effects and robustly with metabolic and cardiovascular harm.

### 6.6 Effects on Beta Cells

Urate-related oxidative stress and inflammation can affect beta-cell function, gradually impairing compensatory secretion. This explains why early hyperinsulinemia maintains glucose while long-term burden reduces secretory capacity and glucose begins to rise.

### 6.7 Why Early Intervention Protects Beta Cells

Long-term high insulin load, lipotoxicity and oxidative stress damage beta cells, reducing mitochondrial function and insulin synthesis. Early lifestyle intervention can protect beta cells by reducing load and delaying decompensation, which is why the intervention window is in the earlier hyperinsulinemic stage rather than after glucose rises.

### 6.8 Explaining the Dual Role of Urate

The dual role of urate helps resolve apparent contradictions. In the extracellular environment it has some antioxidant capacity, but once inside cells or in specific microenvironments it acts pro-oxidant and pro-inflammatory, inducing reactive oxygen species and activating inflammatory pathways. This extracellular antioxidant, intracellular pro-oxidant duality explains why urate is associated both with some protective effects and robustly with metabolic and cardiovascular harm, and it cautions against treating urate as simply good or bad without considering context.

### 6.9 Integrated Picture of the Mechanism

Combining the two directions, urate and insulin resistance form a positive feedback loop: resistance brings hyperinsulinemia, which promotes urate retention, while high urate worsens resistance through endothelial and oxidative mechanisms. This explains the strong cross-sectional association and is compatible with the longitudinal finding that urate may come first. Mechanistic evidence comes largely from animal and cellular experiments, and extrapolation to humans requires caution.

### 6.10 Molecular Pathways Regulating Transporters

Hyperinsulinemia phosphorylates URAT1 at threonine 408 through AKT, increasing its membrane abundance and urate transport activity, while SGK1 induced by high salt activates the same pathway and Arg405 is essential for kinase phosphorylation. At the same time hyperinsulinemia upregulates URAT1 and GLUT9 and downregulates ABCG2 through the IRS pathway, overall promoting urate retention. These molecular details directly connect hyperinsulinemia, hyperuricemia and renal excretion.

### 6.11 Combined Effects of Hyperinsulinemia on the Kidney

The effects of hyperinsulinemia on the kidney go beyond urate. Insulin also promotes sodium reabsorption in the kidney, so compensatory hyperinsulinemia may cause sodium and water retention and participate in raising blood pressure, which together with urate and resistance forms the metabolic basis of hypertension. The kidney is thus the key site where urate, insulin and blood pressure interact.

### 6.12 Mechanistic Details of Fructose Metabolism

Unlike glucose, fructose is metabolized mainly in the liver and is not regulated by insulin. When large amounts of fructose reach the liver, ATP is rapidly consumed and AMP accumulates and is metabolized into urate; fructose also promotes hepatic de novo lipogenesis, visceral fat accumulation and hepatic resistance. Public health focuses on the large amounts of added fructose in processed foods and sugary drinks rather than natural fruit, which is usually accompanied by fiber and nutrients.

### 6.13 Mechanism of Secretory Failure

Long-term high insulin load, lipotoxicity and oxidative stress jointly damage beta cells, reducing mitochondrial function and insulin synthesis and secretion, while islet microcirculation is impaired by reduced nitric oxide. Early beta cells compensate through increased number and secretion, and after long-term injury they decompensate and glucose rises. This explains why glucose appears late and why early lifestyle intervention can protect beta cells by reducing load and delaying decompensation.

### 6.14 Clinical Significance of the Positive Feedback Loop

Because urate and resistance form positive feedback, once entered the loop they may reinforce each other and drive disease progression. Conversely, lifestyle intervention targeting the common root can improve both sides and break the feedback, which is more effective than targeting urate or glucose alone and supports focusing intervention on shared elements such as weight, diet and exercise.

### 6.15 Breaking the Feedback Loop

The positive feedback loop has practical implications for intervention. Because urate and resistance reinforce each other, lifestyle intervention targeting the common root can improve both sides and break the loop, which is more effective than targeting urate or glucose alone. This supports focusing intervention on shared elements such as weight, diet and exercise rather than treating individual markers in isolation.

### 6.16 Shared Intervention Root

Because urate and resistance reinforce each other through shared mechanisms, targeting common elements such as weight, diet and exercise improves both sides more effectively than treating individual markers in isolation. This convergence supports the framework’s emphasis on lifestyle as the common basis of intervention.

### 6.17 Translating Mechanism into Identification Strategy

The mechanism translates directly into identification strategy. Because hyperinsulinemia retains urate through renal transporters, elevated urate in people with normal glucose can serve as a clue to underlying hyperinsulinemia and resistance, prompting more comprehensive assessment. Conversely, because high urate worsens resistance through endothelial and oxidative mechanisms, controlling urate-related factors through lifestyle may help break the feedback loop. These mechanistic links support using urate as an auxiliary stratification signal, but they do not justify routine urate-lowering medication, because human hard endpoint evidence is insufficient.

### 6.18 Boundaries of Mechanistic Evidence

The mechanistic evidence has clear boundaries. Most molecular pathways come from cellular and animal experiments, and the dose and environment in humans may differ, so direct extrapolation requires caution. The appropriate statement is that the mechanism provides a plausible explanation compatible with epidemiology and longitudinal findings, rather than proving direct causation in humans. Retaining this distinction prevents overstating conclusions and respects the limits of current evidence.

## 7 Cut Points and Performance of Screening Tools

### 7.1 Why Cut Points Vary by Population

Because insulin resistance is a continuum, a cut point is essentially a compromise chosen for predicting an outcome such as metabolic syndrome, and therefore varies with population, age, sex and outcome. The following cut points come from real studies and are labeled with their applicable populations.

### 7.2 Different HOMA-IR Cut Points

In a study of healthy Chinese people aged 45 or younger, the optimal HOMA-IR cut point for predicting metabolic syndrome was 1.7 in men and 1.78 in women, with sensitivity and specificity around 0.74 to 0.81. In the primary-care guideline for metabolic dysfunction-associated fatty liver disease, HOMA-IR of 2.5 is used as one criterion of metabolic abnormality. Normal adult HOMA-IR is around 1, and the differences show cut points depend on purpose (Frontiers in Endocrinology, 2021; PubMed Central, 2025a).

### 7.3 TG/HDL-C and HOMA Cut Points in Children

In Chinese obese children, a TG/HDL-C ratio above 1.25 screened metabolic syndrome with sensitivity around 80% and specificity around 75%, outperforming HOMA1-IR above 4.59 (sensitivity 58.7%, specificity 65.5%) and HOMA2-IR above 2.76, suggesting an insulin-independent lipid ratio may be more practical in children (PubMed Central, 2015c).

### 7.4 How to Choose the Appropriate Indicator

Three conditions guide indicator choice. First is detection conditions: if insulin can be reliably measured, HOMA-IR is available; if insulin detection is unstable or costly, indicators relying only on routine assays such as TyG and TG/HDL-C are more reliable. Second is target population, with cut points differing across children, young people and ethnic groups, and indicators and thresholds validated in the corresponding population should be selected. Third is screening purpose, with large-scale stratification valuing simplicity and cost and clinical confirmation allowing dynamic tests. There is no absolute optimum, only choices matching the setting.

### 7.5 Pitfalls of Cross-Study Comparison

Comparing cut points across studies is error-prone because HOMA versions, insulin units, outcome definitions and populations may differ, and similar values do not imply the same meaning. For example the pediatric HOMA1-IR cut point of 4.59 and the adult 1.7 differ greatly because populations, assays and outcomes differ rather than because of contradiction. These backgrounds must be explained in citation to avoid treating cut points as universal numbers detached from context.

### 7.6 Secondary Summary of Indicator Performance

| Indicator | Population/Outcome | Cut point | Sensitivity | Specificity |
| --- | --- | --- | --- | --- |
| HOMA-IR | Chinese men <=45, predicting MetS | 1.7 | about 0.75 | about 0.74 |
| HOMA-IR | Chinese women <=45, predicting MetS | 1.78 | about 0.79 | about 0.81 |
| HOMA-IR | Metabolic fatty liver criterion | 2.5 | — | — |
| TG/HDL-C | Chinese obese children, MetS | >1.25 | about 0.80 | about 0.75 |
| HOMA1-IR | Chinese obese children, MetS | >4.59 | 0.587 | 0.655 |

The figures come from the published studies and were not re-estimated here; a dash indicates the guideline did not present sensitivity or specificity.

## 8 History and Comparison of Metabolic Syndrome Criteria

### 8.1 ATP III and IDF Criteria

The ATP III criteria define metabolic syndrome when three of five components are present: waist circumference, fasting triglycerides, HDL, blood pressure and fasting glucose, with population-specific waist cut points. The IDF criteria make central obesity a necessary condition combined with other components and emphasize ethnic-specific waist thresholds. The core components are similar, differing mainly in whether central obesity is presupposed and in the specific cut points.

### 8.2 Chinese Localization

Chinese criteria use waist cut points suited to local body types, because Chinese people can develop central obesity and insulin resistance at a relatively low BMI. Localized waist and glucose cut points improve identification accuracy in Chinese populations.

### 8.3 Internal Connections Among Components

The components are not independent but connected through insulin resistance and chronic inflammation: central obesity drives resistance, which leads to hyperinsulinemia, elevated blood pressure and dyslipidemia, while hepatic resistance affects glucose and urate. Understanding this shared mechanism captures the essence of the disease better than mechanically counting components. Metabolic syndrome is the common precursor of diabetes, fatty liver, gout and cardiovascular disease, and identifying it matters for overall intervention rather than separately handling individual markers.

### 8.4 Practical Method of Comorbidity Assessment

Comorbidity clustering means that finding one abnormality should prompt screening of other components, assessing glucose, lipids, urate, blood pressure, waist and weight as a whole rather than in isolation. This overall perspective fits the shared mechanism and improves risk identification efficiency, while the advantage of lifestyle intervention is that it can improve multiple components at once, forming the common basis of comorbidity management.

## 9 Risk Assessment and Target Populations

### 9.1 Stratify Before Screening

Screening efficiency depends on prior risk. Universal screening in low-risk populations yields mostly false positives, whereas screening in high-risk populations makes positive results far more likely to reflect true abnormalities. The rational pathway is therefore to stratify first using readily available information and then decide whether to add insulin-related testing.

### 9.2 Major Risk Factors

Recognized high-risk factors include overweight or obesity (especially central obesity), physical inactivity, a family history of diabetes, a history of gestational diabetes, hypertension, dyslipidemia, fatty liver, hyperuricemia, and specific racial or age profiles. These factors share a common pathological basis with insulin resistance, and combining them identifies risk more effectively than relying on any single marker.

### 9.3 Age and the Trend Toward Younger Onset

Age is an important dimension, and the USPSTF sets the starting age for screening at 35 years, yet the trend toward younger onset of diabetes has drawn attention to this threshold. Media reports citing national data note roughly 233 million people with diabetes in China—about one in six adults—with new cases growing faster among younger cohorts, suggesting that young adults with clear risk factors should not be overlooked solely because of age.

### 9.4 Hyperuricemia as a Stratification Factor

Given the consistent association between urate and insulin resistance and its routine availability in checkups, hyperuricemia can serve as a weighting factor in risk stratification. Especially when fasting glucose is normal but serum urate is elevated alongside central obesity or fatty liver, clinicians and individuals should heighten vigilance and consider further metabolic evaluation rather than treating hyperuricemia as an isolated laboratory finding.

### 9.5 Risk Assessment Tools

Structured questionnaires or risk scores incorporating BMI, waist circumference, age, family history, blood pressure, lipids and serum urate can be used for initial stratification, followed by HOMA-IR or OGTT in moderate-to-high-risk individuals. This approach reduces unnecessary testing while avoiding missed detection, identifying appropriate candidates for subsequent intervention.

## 10 Fatty Liver: The Hepatic Manifestation of Insulin Resistance

### 10.1 From NAFLD to MAFLD

Non-alcoholic fatty liver disease is among the most common chronic liver diseases, characterized by hepatic fat accumulation. The proposed rename to metabolic dysfunction-associated fatty liver disease emphasizes its metabolic drivers and links diagnosis more explicitly to obesity, diabetes and insulin resistance.

### 10.2 Bidirectional Relationship with Resistance

Insulin resistance is the core mechanism of fatty liver: hepatic resistance lets free fatty acids enter the liver in large amounts, increasing fat synthesis and causing triglyceride deposition, while fatty liver worsens systemic resistance through inflammatory factors and lipid intermediates in a vicious cycle.

### 10.3 Screening and Assessment

Fatty liver is often found by abdominal ultrasound, which is non-invasive and low-cost but has limited sensitivity for mild steatosis; transient elastography can assess steatosis and fibrosis; transaminases may be normal or mildly elevated. The key to long-term prognosis is the fibrosis stage rather than steatosis alone.

### 10.4 Intervention Centered on Weight Loss

There is no specific drug, and the most effective intervention is lifestyle weight loss, with about 5% weight reduction improving steatosis and larger reductions improving inflammation and fibrosis. Controlling fructose and refined carbohydrates, regular exercise and limiting alcohol are key.

### 10.5 The Vicious Cycle in Detail

The bidirectional relationship forms a vicious cycle. Hepatic resistance lets free fatty acids enter the liver in large amounts, increasing fat synthesis and causing triglyceride deposition, while the fatty liver worsens systemic resistance through inflammatory factors and lipid intermediates. This explains why fatty liver and insulin resistance so often coexist and why weight loss targeting the common root can improve both at once, rather than treating them as separate problems.

### 10.6 Screening and Assessment of Fatty Liver

Fatty liver is commonly detected by abdominal ultrasound, which is non-invasive and low-cost but has limited sensitivity for mild steatosis; transient elastography and related techniques can assess steatosis and fibrosis; serum transaminases may be normal or mildly elevated and cannot by themselves exclude fatty liver. Because fatty liver overlaps heavily with insulin resistance, finding it should prompt systematic assessment of glucose, insulin, lipids, urate and weight, treating it as an entry point for whole-body metabolic risk.

### 10.7 Determining Fibrosis and Long-Term Risk

The key to long-term prognosis is the degree of fibrosis rather than steatosis alone. Most simple fatty liver progresses slowly, while risk rises markedly with inflammation and fibrosis. Assessment should therefore not stop at whether fatty liver exists but also judge the stage of progression, with stronger follow-up and intervention for high-risk individuals, consistent with stratified insulin resistance management.

### 10.8 Weight Loss as the Core Intervention

There is currently no specific drug, and the most effective intervention is lifestyle weight loss: a weight reduction of about 5% can improve steatosis, while larger reductions can improve inflammation and fibrosis. Controlling fructose and refined carbohydrates, regular exercise and limiting alcohol are key, exactly matching overall insulin resistance management.

## 11 Polycystic Ovary Syndrome: Reproductive-Metabolic Manifestation

### 11.1 PCOS and Insulin Resistance

PCOS is a common endocrine disorder in women of reproductive age, manifesting as menstrual irregularity, hyperandrogenism and polycystic ovaries. Insulin resistance and hyperinsulinemia play key roles, with high insulin stimulating ovarian androgen secretion and worsening anovulation.

### 11.2 Assessment and Metabolic Risk

Consensus uses HOMA-IR and QUICKI to assess resistance, and patients have elevated risks of diabetes, fatty liver and cardiovascular disease, requiring attention to both reproductive and metabolic dimensions.

### 11.3 Intervention Features

Lifestyle and weight loss are the basic treatment, and insulin sensitizers such as metformin can improve metabolism, menstruation and ovulation, with some treatments involving reproductive specialist drugs. Long-term management goals shift across life stages, with regular metabolic follow-up even when glucose is normal.

### 11.4 How High Insulin Drives Hyperandrogenism

The mechanism is that high insulin stimulates ovarian androgen secretion and reduces the hepatic binding of sex hormones, increasing free androgen and worsening anovulation and the clinical signs. This directly connects insulin resistance to the reproductive manifestations and explains why insulin sensitizers and lifestyle weight loss can improve both metabolic and reproductive symptoms, rather than treating menstruation and metabolism separately.

### 11.5 Long-Term Management and Metabolic Follow-Up

PCOS is a chronic condition requiring long-term management, with goals shifting across life stages: reproductive-age treatment may focus on ovulation and fertility, while long-term attention addresses diabetes and cardiovascular risk. Patients should have regular glucose, lipid and weight assessment, because underlying insulin resistance may persist even when glucose is normal. Lifestyle and weight management run throughout and form the common basis connecting reproductive and metabolic treatment.

### 11.6 Implications for Identification Strategy

PCOS provides a typical example of how insulin resistance can be identified through other clinical clues while glucose is normal, with menstrual irregularity and hyperandrogenic signs potentially serving as prompts. This supports the identification approach of combining the overall clinical presentation rather than looking only at glucose, and reminds different specialties to remain alert to metabolic resistance.

## 12 Intervention Evidence: Lifestyle and Drugs

### 12.1 Lifestyle Intervention Is the First Choice

The U.S. Diabetes Prevention Program found that over an average of about 2.8 years, intensive lifestyle intervention (weight loss, low-fat diet, regular physical activity) reduced diabetes incidence by 58%, with average weight loss of about 4 kg, while metformin reduced it by 31%. Lifestyle is the first choice because it is most effective and safe (Diabetes Care, 2025; PubMed Central, 2018).

### 12.2 Role and Positioning of Metformin

Metformin reduced diabetes incidence by 31% (95% CI 17% to 43%), with greater effects in more obese people, those with higher fasting glucose and those with a history of gestational diabetes. It is positioned as an adjunct or alternative to lifestyle rather than universal medication and requires clinical assessment.

### 12.3 Mechanism of Metformin

Metformin acts mainly by reducing hepatic gluconeogenesis and improving peripheral insulin sensitivity, while also affecting intestinal glucose absorption and microbiota, usually without causing weight gain and backed by extensive, low-cost experience. Its preventive effect is more pronounced in younger, more obese people and those with higher fasting glucose, with heterogeneous effects rather than uniform response. Common gastrointestinal reactions are mostly tolerable, the rare lactic acidosis warrants caution, and use is limited in markedly impaired renal function.

### 12.4 Application and Safety Boundaries

Metformin is not a universal medication after a positive screen, and its use requires clinical assessment. Positioning the drug as an adjunct or alternative to lifestyle rather than first choice is based on evidence that its effect is weaker than lifestyle and it carries medication burden.

### 12.5 Long-Term Follow-Up: Delay Rather Than Complete Prevention

Long-term DPP Outcomes Study follow-up showed between-group differences narrowing, with lifestyle and metformin reducing incidence by 27% and 18% at 15 years, and roughly 21-year follow-up assessing long-term effects and heterogeneity, suggesting intervention largely delays rather than permanently prevents diabetes (PubMed, 2025; PubMed Central, 2015a).

### 12.6 The Da Qing Study

The Chinese Da Qing study, one of the earliest lifestyle prevention trials, showed reduced diabetes incidence and, over very long follow-up, reductions in microvascular complications, cardiovascular events and all-cause mortality, providing long-term Chinese data alongside the DPP and Finnish studies.

### 12.7 Positioning and Boundaries of Newer Drugs

GLP-1 receptor agonists and SGLT2 inhibitors have strengthened evidence for weight loss, glucose lowering and cardiac and renal protection, offering new options for people with obesity or cardiovascular and kidney risk, but they are more costly and each has indications and adverse effects and is not routine after a positive screen. Thiazolidinediones directly enhance sensitivity but cause weight gain and edema. The common feature is that these drugs require individualized clinical selection, and the existence of effective drugs does not justify expanding screening and medication, with intervention remaining lifestyle-based. Urate-lowering drugs such as allopurinol and febuxostat are mainly for gout and specific hyperuricemia, and evidence is insufficient to use them routinely for insulin resistance.

### 12.8 Dietary Patterns and Mechanisms

The Mediterranean and DASH diets improve insulin sensitivity and cardiovascular risk, with shared principles of limiting sugary drinks, fructose, refined carbohydrates and processed foods while increasing fiber and quality protein. Long-term adherence is more important than short-term extreme dieting.

### 12.9 Exercise Types and Dosing

Aerobic exercise improves glucose and cardiorespiratory fitness, resistance training increases muscle mass and glucose uptake, and reducing sedentary time matters. Combining aerobic and resistance training with realistic, sustainable goals is recommended.

### 12.10 Weight, Sleep and Stress Management

Moderate sustainable weight loss is among the most effective factors, while sleep deprivation and sleep apnea, along with stress and cortisol, worsen resistance and are substantive parts of the intervention.

### 12.11 Other Glucose-Lowering and Weight-Loss Drugs

Thiazolidinediones directly enhance sensitivity but cause weight gain and edema; GLP-1 receptor agonists provide substantial weight loss and metabolic benefits; SGLT2 inhibitors offer cardiac and renal protection. Each requires clinical assessment and is not routine after a positive screen. Urate-lowering drugs such as allopurinol and febuxostat are mainly for gout and specific hyperuricemia, and evidence is insufficient to use them routinely for insulin resistance.

### 12.12 Why Diet Improves Resistance

Diet improves resistance through multiple mechanisms. Reducing refined carbohydrates and fructose lowers glucose fluctuations and insulin demand and decreases hepatic lipogenesis; increasing fiber helps delay glucose absorption and improve microbiota; quality protein and healthy fats increase satiety and reduce overeating. The weight loss from total calorie control in turn improves sensitivity through adipose tissue, inflammation and lipotoxicity. For people with hyperuricemia, limiting high-fructose drinks and high-purine foods and ensuring hydration also lower urate, showing the multiple benefits of dietary intervention.

### 12.13 Sustainability Over Short-Term Extremes

A consensus in nutritional evidence is that a long-term sustainable dietary pattern is superior to short-term extreme dieting. The DPP target was not dramatic weight loss but moderate, sustained reduction and habit change, consistent with its long-term effect. Emphasizing overall food structure and avoiding treating any single nutrient as absolute helps improve adherence and reduce rebound.

### 12.14 The Role of Food Structure

A practical dietary principle is to emphasize overall food structure rather than a single nutrient. Reducing sugary drinks and added fructose, replacing refined carbohydrates with whole grains, increasing vegetables and fiber, choosing quality protein and healthy fats, and controlling total calories together improve insulin sensitivity and urate. For people with hyperuricemia, limiting high-fructose drinks and high-purine foods and ensuring hydration are particularly important, showing the multiple benefits of the same dietary pattern.

### 12.15 Multiple Benefits of One Dietary Pattern

The same dietary pattern can improve insulin sensitivity, lipids and urate simultaneously, reducing glucose fluctuations and insulin demand while supporting healthier microbiota. This shared benefit is why lifestyle intervention is the first choice and why it can address multiple components of metabolic syndrome at once.

### 12.16 Exercise Dosing and Realistic Advice

Evidence generally recommends a certain weekly cumulative amount of moderate-intensity aerobic activity with regular resistance training, while reducing continuous sedentary time. For previously sedentary people, even below the ideal dose, increasing daily activity brings benefit, so starting from low, sustainable goals is more realistic, and integrating activity into daily life for long-term maintenance matters more than short-term high intensity.

### 12.17 Metabolic Effects of Sleep and Apnea

Sleep deprivation and obstructive sleep apnea disrupt hormonal rhythms, raise inflammation and sympathetic activity and worsen resistance, while the intermittent hypoxia from apnea affects glucose and blood pressure. Ensuring adequate sleep and diagnosing and treating apnea are substantive parts of lifestyle intervention, especially in people with obesity and snoring. Stress and abnormal cortisol also participate through appetite and glucose.

### 12.18 Stress and Cortisol in Metabolism

Stress and abnormal cortisol also participate through appetite and glucose regulation, and chronic stress may promote overeating and visceral fat accumulation while worsening insulin sensitivity. Together with sleep and apnea, these are substantive parts of lifestyle intervention rather than secondary details, especially in people with obesity and long-term work pressure.

### 12.19 Common Principles of Drug Use

Although the drugs differ in mechanism, they share the principle of being adjuncts to lifestyle rather than routine treatment after a positive screen, with choices based on individual risk, comorbidity and cost through clinical assessment. The existence of effective drugs does not justify expanding screening and medication, because all have adverse effects and costs, and for most people with prediabetes lifestyle already provides the main benefit.

### 12.20 Referral Value of Structured Programs

A practical lesson from DPP-type evidence is that referring screen-positive people to structured, group-based prevention programs works better than oral advice alone. Structured programs improve adherence through regular contact, behavioral goals, peer support and follow-up, translating trial efficacy into real-world effect, which is why USPSTF emphasizes providing or referring to effective preventive intervention.

### 12.21 Translating Trial Evidence into Practice

The practical lesson from DPP-type evidence is that structured, group-based prevention programs work better than oral advice alone, improving adherence through regular contact, behavioral goals, peer support and follow-up. This is why USPSTF emphasizes providing or referring to effective preventive intervention, and why screening should be linked to accessible programs rather than standing alone.

## 13 Net Benefit and Harms of Screening

### 13.1 Evidence Supporting Screening

USPSTF in 2021 recommended screening for prediabetes and type 2 diabetes in asymptomatic overweight and obese adults aged 35 to 70, with referral to effective preventive intervention, a B recommendation judging moderate net benefit (U.S. Preventive Services Task Force, 2021).

### 13.2 Evidence Against Expanding Diagnosis

More than half of people diagnosed with prediabetes never develop diabetes in their lifetime; even for the best predictor, impaired glucose tolerance, more than half remain free of diabetes after 10 years, and about two-thirds of those with impaired fasting glucose do not progress. WHO does not treat prediabetes as a diagnostic category (PubMed Central, 2022; Science, 2019).

### 13.3 The Core of the Opposing Evidence

The opposing evidence centers on natural history and diagnostic categories. More than half of people diagnosed with prediabetes never develop diabetes in their lifetime, and even for the best predictor, impaired glucose tolerance, more than half remain free of diabetes after 10 years, while WHO does not treat prediabetes as a diagnostic category. These facts show that broad labeling contains a real overdiagnosis component, which should be reduced through risk stratification rather than ignored.

### 13.4 Psychological and Social Costs of Labeling

Labeling can bring health anxiety, stigma and unnecessary medical use, and borderline results are repeatedly reclassified due to biological and assay variation. False positives trigger further tests and potentially unnecessary medication, with costs and potential harm.

### 13.5 Conditional Nature of Net Benefit

Net benefit depends on prior population risk, test performance and the quality of follow-up intervention, being more likely positive in high-risk groups with accessible lifestyle intervention and potentially offset by harms in universal screening of low-risk populations.

### 13.6 Specific Types of Harm

The harms of screening fall into several categories: direct examination burden including blood draws, time and OGTT discomfort; the cascade of tests and potentially unnecessary medication triggered by false positives, with drugs carrying side effects; psychological and behavioral effects such as anxiety, stigma and patient identity that can reduce quality of life; and opportunity cost, as excessive investment in low-risk people crowds out resources that could help high-risk individuals.

### 13.7 Re-emphasizing Progression Rate Evidence

The strongest opposing evidence comes from natural history: prospective studies and meta-analyses show even for the best predictor, impaired glucose tolerance, more than half remain free of diabetes after 10 years, about two-thirds of those with impaired fasting glucose do not progress, and reviews note more than half of people with prediabetes never progress in their lifetime. A substantial proportion of those labeled would therefore not have become ill, containing a real overdiagnosis component at the population level that must be reduced to a reasonable range through risk stratification.

## 14 Identification and Screening in Special Populations

### 14.1 Children and Adolescents

Childhood obesity brings insulin resistance and type 2 diabetes at younger ages, and screening requires caution because growth itself affects insulin and HOMA, with validation in children limited. Assessment is usually focused on those with obesity, family history or acanthosis nigricans rather than universal screening, and family-based lifestyle intervention is preferred.

### 14.2 Older Adults

Insulin sensitivity declines with age, and screening decisions in older adults should account for life expectancy, functional status and intervention benefit, avoiding excessive testing and treatment in those with limited life expectancy.

### 14.3 Pregnant Women and Gestational Diabetes

Insulin resistance increases physiologically during pregnancy, and women with a history of gestational diabetes have a markedly elevated future risk of type 2 diabetes, making them a key group for long-term postpartum follow-up even when glucose returns to normal.

### 14.4 Racial and Ethnic Differences

Populations differ in body fat distribution, HbA1c and insulin sensitivity; Asians develop central obesity and resistance at lower BMI, and people of black African heritage have systematically higher glycated values. Ethnic-specific waist and cut points should therefore be used.

### 14.5 Practical Implications of Ethnic Differences

Ethnic differences have practical implications for cut points. Asians develop central obesity and resistance at lower BMI, so relying on BMI alone may miss normal-weight people with metabolic problems, and waist and metabolic indicators should be emphasized. People of black African heritage may have systematically higher glycated values, so HbA1c interpretation requires caution. These differences support using ethnic-specific waist and cut points rather than a single universal standard.

### 14.6 Multimorbidity and High-Risk Lifestyles

People with hypertension, chronic kidney disease, cardiovascular disease or drugs affecting metabolism have elevated risk, as do those with sedentary, high-sugar diets, poor sleep, smoking or chronic stress, for whom early health promotion is emphasized.

### 14.7 Special Principles of Pediatric Screening

Childhood screening must account for growth and development. Formulas such as HOMA have limited validation in children, and growth hormone and developmental stages themselves affect insulin, so in children greater emphasis is placed on clinical signs such as obesity, family history and acanthosis nigricans rather than universal testing or mechanically applying adult cut points. Pediatric intervention is based mainly on family-participated lifestyle change, avoiding drug overuse and the psychological impact of early labeling.

### 14.8 Postpartum Management of Gestational Diabetes

Women with a history of gestational diabetes are a key high-risk group for future type 2 diabetes, and even when glucose returns to normal after delivery, underlying insulin resistance may persist, so long-term, regular glucose follow-up is needed rather than stopping after one normal postpartum test. Lifestyle, weight management and, when necessary, drug intervention have more evidence in this group, in which the preventive role of metformin has received attention.

### 14.9 Lifestyle Factors as Modifiable Risk

Sedentary behavior, high-sugar diets, poor sleep, smoking and chronic stress are modifiable factors that worsen insulin resistance and often cluster in the same individuals. Their value for identification is that they can be assessed without laboratory tests and incorporated into risk stratification, while for intervention they are directly actionable, supporting early health promotion even before any abnormality appears.

## 15 Probabilistic Reasoning: What a Positive Result Means

### 15.1 Prior Probability Determines Posterior Probability

Screening is fundamentally Bayesian updating: the pre-test probability (prior), combined with sensitivity and specificity, determines the post-test probability (posterior). The same positive result has a high posterior in high-risk groups and a low posterior in low-risk groups, mathematically explaining why stratification comes first.

### 15.2 Illustrative Figures, Not Real Individuals

To illustrate, suppose a test has sensitivity about 0.8 and specificity about 0.75; in a population with 10% prevalence, the posterior probability among positives is about 0.26, whereas in a high-risk population with 40% prevalence the same test gives a posterior of about 0.68. These figures only demonstrate the Bayesian formula and do not represent any specific test or person.

### 15.3 Why Low-Prevalence Screening Produces Many False Positives

In a low-prevalence population, even with reasonable specificity the large absolute number of healthy people makes total false positives exceed true positives, lowering the positive predictive value. This is the probabilistic root of inefficient universal screening and overdiagnosis.

### 15.4 Series and Parallel Testing

An inexpensive initial test followed by a more specific confirmation (series) raises posterior probability but may reduce sensitivity, while multiple simultaneous tests (parallel) raise sensitivity but increase false positives. Using OGTT to confirm an initial positive follows series logic.

### 15.5 Full Bayesian Expression and Likelihood Ratios

Let D denote disease and a plus sign a positive test; the posterior probability equals sensitivity times prior divided by the total probability of a positive result, which sums true and false positives. In practice, prior odds times the positive likelihood ratio give posterior odds, and the positive likelihood ratio is sensitivity divided by the false-positive rate. Decision curve analysis compares the net benefit of intervention across threshold probabilities, connecting test results to the subjective trade-off between missed diagnosis and overtreatment.

### 15.6 Decision Curve Analysis and Threshold Probability

Decision curve analysis compares the net benefit of intervention across different threshold probabilities, where the threshold reflects the individual’s relative weighting of missed diagnosis and overtreatment. When the probability of disease is above the threshold, intervention is preferred; below it, observation is preferred. This connects test results to subjective trade-offs rather than mechanically applying a fixed cut point, and the net benefit of a strategy should be judged against the intervention threshold in the actual population.

### 15.7 Practical Value of Likelihood Ratios

Likelihood ratios are convenient tools for updating probabilities. The positive likelihood ratio is sensitivity divided by the false-positive rate, and prior odds multiplied by it give posterior odds, allowing quick estimation without recalculating the full formula. The positive likelihood ratio being close to 1 means the test adds little discrimination, while a high value substantially raises posterior probability.

### 15.8 Role of Urate in Probability Updating

Hyperuricemia acts as an independent prior-weighting piece of information, raising the pre-test risk so that subsequent tests have more meaningful posteriors, but it is not itself a basis for diagnosis and should be combined with other information rather than deciding alone.

## 16 Positions of Major Guidelines

### 16.1 USPSTF: A B Recommendation in a Limited Population

USPSTF focuses on overweight and obese adults aged 35 to 70, recommending screening and referral to preventive intervention with a B grade and emphasizing action within a defined population rather than universal screening.

### 16.2 ADA: A More Active Prediabetes Framework

The American Diabetes Association uses relatively active prediabetes standards with lower fasting glucose and HbA1c thresholds, covering more people and facilitating early intervention but drawing criticism for overdiagnosis.

### 16.3 WHO: No Prediabetes Diagnostic Category

WHO and other bodies do not treat prediabetes as an independent diagnostic category, doubting inevitable progression and treatment benefit and emphasizing avoiding the medicalization of risk states.

### 16.4 Chinese Local Guidelines

Chinese diabetes and fatty liver guidelines use population-specific standards, with HOMA-IR of 2.5 and fasting triglycerides of 1.70 mmol/L among metabolic criteria, while the China CDC highlights how different glucose indicators produce different prevalence.

### 16.5 Sources of Guideline Disagreement

The disagreement lies in value judgments about where to draw the line on a continuum and how to weigh labeling costs against intervention benefits, rather than in contradictory facts.

### 16.6 How to Use the Differing Guidelines

The differing guidelines are not mutually exclusive facts but reflect different value judgments. For practical decisions, the restrained approach of USPSTF, limited to the high-risk population and linked to intervention, offers a reasonable balance, while the active ADA framework helps identify more people and the WHO position warns against overdiagnosis. Combining local prevalence and health resources, risk stratification and adequate communication allow the strengths of each guideline to be used without mechanically following one standard.

### 16.7 Shared Points Despite Disagreement

The guidelines also share important ground: they recognize insulin resistance as a key precursor, support lifestyle intervention for high-risk people, and do not recommend indiscriminate medication. The disagreement lies mainly in the breadth of the labeled population and the cut points, not in the core judgment that lifestyle is effective and should be emphasized.

## 17 Economics and Implementation of Screening

### 17.1 Number Needed to Treat and Cost Effectiveness

The number needed to treat measures how many people must be treated to avoid one adverse outcome, and cost-effectiveness analysis compares total costs with health output, commonly using quality-adjusted life years. Targeting high-risk groups, using low-cost indicators such as TyG and group lifestyle programs is generally more cost-effective than universal screening.

### 17.2 Interpreting the Number Needed to Treat

The number needed to treat is the inverse of the absolute risk reduction and is intuitive for communicating intervention value, but it depends heavily on baseline risk and follow-up time. In high-risk populations with high event rates, the number needed to treat is smaller and intervention more efficient, while in low-risk populations it becomes large and may be offset by costs and harms. This again supports concentrating intervention in high-risk groups rather than treating the whole population.

### 17.3 Key Factors Affecting Economics

Economics are highly sensitive to prior risk, test cost and intervention effectiveness, while overdiagnosis, low adherence and complications reduce net benefit, again supporting risk stratification, low-cost indicators and group intervention.

### 17.4 Feasibility in Primary Care and Checkup Settings

Fasting glucose, lipids and urate are already routine, so calculating TyG or adding insulin tests for high-risk individuals has low marginal cost and strong operability, while clamps and universal OGTT are unsuitable at scale. Screening creates no value without accessible follow-up intervention, so avoiding screening without management is essential.

### 17.5 Methods of Cost-Effectiveness Analysis

Cost-effectiveness analysis compares the full costs of screening and intervention with health output, commonly using quality-adjusted life years as a unified output, calculating the cost per additional quality-adjusted life year and judging worth against a social willingness-to-pay threshold. Models typically incorporate prevalence, test performance, adherence, intervention effect, disease progression and long-term complications, and differing assumptions significantly affect conclusions, so understanding the assumptions matters more than remembering a single result.

### 17.6 Resource Allocation in Practice

In a health system with limited resources, using the already routine low-cost glucose, lipid and urate items for risk stratification and then adding tests for high-risk individuals is the path with the lowest marginal cost. The unsuitability of clamps and universal OGTT at scale determines the dominance of stratified, series strategies. Resource allocation should first ensure identification and intervention accessibility in high-risk groups rather than pursuing comprehensive testing of the whole population, consistent with cost-effectiveness evidence.

### 17.7 Feasibility in Primary Care and Checkup Settings

Fasting glucose, lipids and urate are already widely performed in routine checkups, and calculating TyG or adding insulin tests for high-risk individuals on this basis has low marginal cost and strong operability. Screening does not improve health by itself, and value is realized through follow-up intervention, so if accessible lifestyle programs and follow-up capacity are lacking, screening only produces labels without benefit, making it essential to assess intervention resources alongside screening.

### 17.8 Avoiding Screening Without Management

A practical constraint is that screening creates no value without accessible follow-up intervention. If lifestyle programs and follow-up capacity are lacking, screening only produces labels without benefit, so intervention resources should be assessed alongside screening. This is why the framework emphasizes referral to structured programs and why identification should be scaled to match management capacity.

## 18 Health Equity and Future Research

### 18.1 Social Determinants of Health

Obesity, diabetes and hyperuricemia burden socially vulnerable groups more heavily through food environments, exercise space, health knowledge and medical access, and individual screening alone cannot change structural factors. Community-level programs, peer support and digital tools can improve access, though the digital divide requires attention.

### 18.2 Uncertainty and Future Directions

Open questions include whether urate is an independent causal factor in humans and whether urate lowering improves hard endpoints, optimal cut points across populations, long-term maintenance of lifestyle intervention, and the role of microbiota, biomarkers and digital health tools. Long-term multicenter studies with hard endpoints are most valuable.

### 18.3 Social Determinants of Health

The distribution of metabolic disease is strongly influenced by social determinants. Food environments, such as the accessibility of cheap high-energy foods, safe exercise space, health knowledge, work rhythms and medical access all affect the occurrence and management of obesity, diabetes and hyperuricemia. Individual screening and advice alone cannot change structural factors, and group prevention requires environmental and policy support, such as improving nutrition labeling, building public exercise facilities and supporting workplace health programs.

### 18.4 Community and Digital Intervention

Community-level group lifestyle programs, peer support and follow-up can improve intervention accessibility and adherence, and digital health tools such as apps, wearables and remote follow-up reduce long-term management costs, especially in resource-limited areas, but attention to the digital divide is needed to avoid technology widening inequality. Combining community, digital tools and clinical resources is a realistic direction for improving population net benefit.

### 18.5 Environmental and Policy Support

Individual screening and advice cannot change structural factors, and group prevention requires environmental and policy support, such as improving nutrition labeling, building public exercise facilities and supporting workplace health programs. This recognizes that metabolic disease is shaped by social determinants rather than individual choice alone.

### 18.6 The Digital Divide and Accessibility

Digital tools can reduce long-term management costs, but the digital divide in devices, network and digital literacy may make technology benefit groups with better resources while leaving vulnerable populations behind. Digital intervention should therefore be combined with community and offline support, and usability and accessibility should be considered in design rather than assuming technology automatically improves equity.

### 18.7 Priority Research Questions

By impact on decision-making, several questions deserve priority: hard endpoint evidence on whether urate lowering or different screening strategies truly reduce cardiovascular events, kidney disease and death rather than merely improving laboratory markers; local cut points systematically validated across Chinese populations and age groups; and long-term maintenance and generalizability of intervention, especially how to maintain lifestyle adherence in real community conditions.

### 18.8 Methodological Improvement Directions

Methodologically, long-term multicenter cohorts, unified assay standardization, randomized trials with hard endpoints and standardized cost-effectiveness analysis all help reduce current uncertainty. Multi-omics, wearables and machine learning offer new tools for risk prediction, but new methods still require rigorous validation and demonstrated incremental value to avoid technology-driven over-screening.

## 19 The Decision Framework for Stratified Screening

### 19.1 General Principles

The framework follows three principles: stratify risk, then choose the test, then intervene and follow up; prefer safe and effective lifestyle intervention; and remain restrained toward borderline results to avoid easy labeling. It is oriented to public health and clinical process design rather than individuals.

### 19.2 Step One: Risk Stratification

Structured scores weighting age, BMI, waist, blood pressure, glucose, lipids, urate, family history and lifestyle divide people into low, medium and high risk. Low-risk individuals focus on health promotion and regular review without immediate complex testing, while medium and high-risk individuals proceed.

### 19.3 Step Two: Choosing Tests

Medium and high-risk individuals can first have fasting indicators such as HOMA-IR or TyG, with positive or suspicious cases confirmed by OGTT and insulin release, using a series strategy to improve credibility and reduce false positives.

### 19.4 Step Three: Intervention and Referral

Those with confirmed resistance or prediabetes are preferably referred to structured lifestyle programs targeting moderate weight loss, healthy diet and regular exercise, with drugs such as metformin considered only after clinical assessment.

### 19.5 Step Four: Communication and Follow-Up

The meaning of labels is fully communicated, explaining that risk is not disease and many do not progress, while borderline results are confirmed by repeated measurement and regular follow-up observes trends rather than a single determination. Hyperuricemia is included as a stratification and follow-up indicator but does not directly lead to urate-lowering medication.

### 19.6 Quality Control and Implementation

Unified fasting and blood collection standards, validated methods, labeled units and HOMA versions, and trained communication ensure comparability and restrained labeling. Digital tools can assist calculation and reminders but should not be treated as diagnosis.

### 19.7 Indicators to Observe During Follow-Up

Follow-up is not repeated diagnosis but observation of risk trajectories. Weight, waist, blood pressure, fasting glucose, HbA1c, lipids, urate and, when necessary, HOMA-IR can be monitored periodically, with trends assessed alongside lifestyle adherence. Improving indicators show intervention is effective, while persistent rises suggest the need to reassess, strengthen intervention or refer to specialists. For borderline results, judging by the trend of repeated measurements rather than a single value reduces misclassification from biological fluctuation.

### 19.8 Quality Control in Implementation

Framework implementation requires quality control: unified fasting and blood collection standards, selection of validated methods, explicit labeling of units and HOMA versions, and training of participants in communication skills, to ensure comparable results across institutions and restrained use of labels. Digital tools can assist automated calculation of TyG, risk scores and follow-up reminders, but algorithm output should not be treated directly as diagnosis.

### 19.9 Practical Role of Hyperuricemia

Hyperuricemia is included as a stratification and follow-up indicator that prompts more comprehensive metabolic assessment, but it does not directly lead to urate-lowering medication; improving lifestyle and controlling weight often improve urate and resistance simultaneously.

## 20 Discussion

### 20.1 Distinguishing Association, Mechanism and Causation

Cross-sectional studies establish association, longitudinal cross-lagged analysis suggests urate may come first, and cellular and animal experiments provide mechanism, but together these still do not prove urate is an independent direct cause in humans. The appropriate statement is that evidence supports causal possibility without confirming causation.

### 20.2 Dialectic of Missed Detection and Overdiagnosis

Missed detection and overdiagnosis are two sides of the line-drawing problem on the same continuum. Risk stratification and Bayesian reasoning resolve it by concentrating more sensitive tests in people with high prior risk, maximizing net benefit with limited resources.

### 20.3 Realistic Expectations for Intervention

Lifestyle intervention is effective, but long-term follow-up shows mainly delay rather than permanent prevention, and many people with prediabetes do not progress. Delaying disease and reducing complications are real benefits, but complete prevention should not be promised.

### 20.4 Realistic Expectations in Practice

Realistic expectations matter for both individuals and policy. Lifestyle intervention is effective and safe, but long-term follow-up shows it mainly delays rather than permanently prevents diabetes, and many people with prediabetes do not progress. Delaying disease and reducing complications are genuine benefits worth pursuing, but promising complete prevention would overstate the evidence. The practical focus should therefore be on sustainable habit change and risk reduction rather than on a single result or short-term dramatic weight loss.

### 20.5 How to Handle the Controversy

The controversy over screening is best handled by keeping the factual consensus and value judgment separate. There is no dispute that insulin resistance is the common ground of multisystem disease and that lifestyle intervention is effective; the disagreement concerns where to draw the line on a continuum and how to weigh labeling against benefit. Risk stratification and probabilistic reasoning provide a practical way to handle this rather than forcing a universal answer, letting the balance vary with population risk and intervention resources.

### 20.6 Shared Ground and Disagreement

There is broad factual consensus that insulin resistance is the common ground of multisystem metabolic disease, urate is robustly linked through bidirectional mechanisms, and lifestyle intervention is effective and safe. Disagreement centers on cut points and the trade-off between labeling and benefit.

### 20.7 Clinical, Public Health and Policy Implications

Clinicians should not treat normal fasting glucose as sufficient to exclude metabolic problems, while public health should focus on stratified risk and accessible intervention. Guidelines should dynamically update using local prevalence, cut-point research and health resources, and clinician-patient communication should explain probabilities and realistic expectations through shared decision-making.

### 20.8 Clinician-Patient Communication and Shared Decision-Making

The psychological cost of screening and labeling makes communication part of net benefit. Clinicians should explain that risk is not disease, that many do not progress, and the expected benefits and limitations of intervention, letting individuals participate in decisions on the basis of understood probabilities rather than passively accepting a patient identity. Good communication reduces anxiety and improves intervention adherence, bringing the negative impact of labeling within a reasonable range. The core of expectation management is to clearly present probabilistic information and realistic expectations while explaining the genuine benefits of lifestyle.

### 20.9 Dynamic Guideline Update Mechanism

Medical evidence continues to update, and cut points and recommendations should adjust dynamically with high-quality studies and local data rather than pursuing a one-time conclusion. Establishing guideline update and evidence monitoring mechanisms, combined with national prevalence, health resources and population characteristics, better ensures screening net benefit than simply copying international standards and allows timely adjustment when evidence changes.

### 20.10 Method of Evidence Integration

This paper uses different types of evidence according to the conclusions they can support: randomized trials for intervention effects, prospective cohorts for natural history and prediction, cross-sectional studies for association, and mechanistic experiments for explanation. This avoids treating association as causation or mechanism as human fact. In secondary analysis all figures remain faithful to the original and are labeled with population and time, without re-estimating or combining heterogeneous studies, which is the basic methodological constraint ensuring credible conclusions.

### 20.11 Implications Across Levels

At the clinical level, normal fasting glucose should not be treated as sufficient to exclude metabolic problems, and overall risk clustering should prompt further assessment. At the public health level, stratified risk and accessible intervention matter more than universal testing. At the policy level, guidelines should dynamically update using local prevalence, cut-point research and health resources, and clinician-patient communication should explain probabilities and realistic expectations through shared decision-making.

### 20.12 Keeping Conclusions Proportional to Evidence

A core discipline is keeping conclusions proportional to the evidence: randomized trials support intervention effects, cohorts support natural history and prediction, cross-sectional studies support association, and mechanistic experiments support explanation. This avoids treating association as causation or mechanism as human fact, and it retains the uncertainty appropriate to the current literature. Where evidence is observational or mechanistic, the paper deliberately states possibility rather than certainty, and it avoids promising individual outcomes that the literature cannot support.

## 21 Limitations and scope

### 21.1 Methodological Limitations

As a literature review and secondary analysis, no primary data were collected and all figures come from published studies that cannot be re-verified here; heterogeneity across populations, assays and cut points makes direct comparison cautious.

### 21.2 Heterogeneity and Comparison

Heterogeneity across studies in population, assays, cut points and follow-up length limits direct comparison of figures, and the respective context must be retained.

### 21.3 Limitations of the Evidence

Mechanistic evidence comes largely from animal and cellular experiments, insulin assays lack unified standards, and some epidemiological figures come from older surveys or specific populations and cannot be generalized simply.

### 21.4 Conclusions That Cannot Be Drawn

It cannot be concluded that elevated urate necessarily causes diabetes or that urate-lowering drugs should routinely treat resistance, that normal glucose guarantees no problem, that prediabetes inevitably progresses, or any individual diagnosis or regimen. This paper explicitly offers no individual clinical advice.

### 21.5 Evidence Grades and Heterogeneity

Different types of evidence have different reliability. Randomized controlled trials such as DPP provide stronger causal inference for intervention effects, prospective cohorts are valuable for natural history and prediction, cross-sectional studies only provide association, and cellular and animal experiments provide mechanism with limited extrapolation. This paper distinguishes conclusion strength according to these grades. Heterogeneity across studies in population, assays, cut points and follow-up length limits simple combination of figures, and the respective context must be retained.

### 21.6 Publication Bias and Evidence Updating

Publication bias also warrants caution, as positive and significant results are more likely to be published, potentially biasing the literature toward showing association or effect. Medical evidence updates continuously, and this paper is based on verifiable current literature; future large studies and guideline revisions may change specific cut points and recommendations, so readers should consult the latest materials rather than treating the figures here as final.

### 21.7 Boundaries of Individual Application

The conclusions are oriented to public health and process design rather than individuals. The paper cannot provide individual diagnosis, treatment or medication advice, and specific results must be interpreted by clinicians using the full history, examination and repeat measurement. The illustrative probability figures demonstrate the Bayesian formula only and do not represent any specific test or person. These boundaries are stated explicitly to avoid misuse of the general framework for individual decisions.

### 21.8 Avoiding Misuse of Illustrative Figures

The illustrative probability figures demonstrate the Bayesian formula only and do not represent any specific test or person, so they should not be used to estimate individual risk. Specific results must be interpreted by clinicians using the full history and repeat measurement.

### 21.9 Scope of Secondary Analysis

As secondary analysis, all figures remain faithful to the published originals and were not re-estimated or combined here. Heterogeneity across studies limits direct comparison, and the respective populations, assays and cut points must be retained. This is a methodological constraint rather than a mere formality, because treating heterogeneous figures as directly comparable would distort the conclusions.

## 22 Conclusion

Normal fasting glucose does not mean healthy metabolism. Before glucose becomes abnormal, insulin resistance often exists and is masked by compensatory hyperinsulinemia that maintains normal glucose, so testing glucose alone misses the intervention window. Hyperuricemia is robustly associated with insulin resistance, and longitudinal and mechanistic evidence suggests the two may be mutually causal in a positive feedback loop, making serum urate an auxiliary clue for risk stratification. The clamp is the gold standard, while HOMA-IR, TyG and TG/HDL-C are surrogates suitable for large-scale use, with population-specific cut points. Lifestyle intervention is the first choice and can significantly delay diabetes, with drugs only as adjuncts. The net benefit of screening depends on prior risk, and Bayesian reasoning shows stratified screening with series confirmation in high-risk groups is preferable to universal addition of tests, while acknowledging the real costs of labeling, false positives and overdiagnosis. The reasonable strategy centers on risk stratification, lifestyle first and adequate communication between early detection and avoiding excess, with respect for uncertainty. Readers should understand glucose, lipids, urate and waist as interrelated overall signals, maintain long-term healthy lifestyles, and seek professional assessment when there are clear risk factors or abnormal results, while avoiding unnecessary anxiety and excessive testing.

## AI use statement

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. All cited studies, figures and guidelines come from verifiable public sources, and no data, experiments, citations or review status were fabricated; illustrative probability calculations are explicitly labeled as demonstrations rather than real individual results. This paper offers no individual clinical advice.

## References

- Cohort, C. L. (2017). *Temporal relationship between serum uric acid and insulin resistance: Cross-lagged analysis of 8,543 adults*. [https://doi.org/10.1161/HYPERTENSIONAHA.117.09508](https://doi.org/10.1161/HYPERTENSIONAHA.117.09508)

- Diabetes Care. (2025). *Diabetes prevention program: Lifestyle intervention reduced incidence by 58*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC12178622/pdf/dc250014.pdf](https://pmc.ncbi.nlm.nih.gov/articles/PMC12178622/pdf/dc250014.pdf)

- Endotext. (2024). *Assessing insulin sensitivity and resistance in humans*. [https://www.endotext.org/wp-content/uploads/pdfs/assessing-insulin-sensitivity-and-resistance-in-humans.pdf](https://www.endotext.org/wp-content/uploads/pdfs/assessing-insulin-sensitivity-and-resistance-in-humans.pdf)

- Frontiers in Endocrinology. (2021). *HOMA-IR cut points for metabolic syndrome in chinese adults aged 45 or younger: 1.7 in men and 1.78 in women*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC8767049/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8767049/)

- Journal of Clinical Investigation. (2025). *Gene-environment interaction through SLC22A12 (URAT1): AKT phosphorylation of URAT1-Thr408 and SGK1 pathway*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC12077893/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12077893/)

- PubMed. (2025). *21-year follow-up of the diabetes prevention program and outcomes study*. [https://pubmed-d.ncbi.nlm.nih.gov/40311647/](https://pubmed-d.ncbi.nlm.nih.gov/40311647/)

- PubMed Central. (2015a). *DPP outcomes study at 15 years: Lifestyle 27*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC4623946/pdf/nihms726663.pdf](https://pmc.ncbi.nlm.nih.gov/articles/PMC4623946/pdf/nihms726663.pdf)

- PubMed Central. (2015b). *HOMA model formulas: HOMA-IR and related indices*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC4685128/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4685128/)

- PubMed Central. (2015c). *TG/HDL-c ratio above 1.25 for metabolic syndrome in chinese obese children: Sensitivity 80*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC4587405/pdf/12887_2015_Article_456.pdf](https://pmc.ncbi.nlm.nih.gov/articles/PMC4587405/pdf/12887_2015_Article_456.pdf)

- PubMed Central. (2018). *Metformin reduced diabetes incidence by 31*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC6243218/](https://pmc.ncbi.nlm.nih.gov/articles/PMC6243218/)

- PubMed Central. (2022). *More than half of people with prediabetes never progress to diabetes: Overdiagnosis and reclassification evidence*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC9314822/](https://pmc.ncbi.nlm.nih.gov/articles/PMC9314822/)

- PubMed Central. (2025a). *Primary care guideline for metabolic dysfunction-associated fatty liver disease: HOMA-IR 2.5 and triglycerides 1.70 mmol/l*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC12869176/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12869176/)

- PubMed Central. (2025b). *Serum uric acid and HOMA-IR in non-diabetic subjects: Adjusted beta 0.21 and threshold above 400 micromol/l*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC12028212/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12028212/)

- PubMed Central. (2025c). *Shared mechanisms: Hyperinsulinemia stimulates URAT1 and GLUT9, reduces ABCG2 through IRS signaling*. [https://pmc.ncbi.nlm.nih.gov/articles/PMC12631595/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12631595/)

- Science. (2019). *WHO declines to treat prediabetes as a diagnostic category*. [https://www.science.org/doi/full/10.1126/science.363.6431.1026](https://www.science.org/doi/full/10.1126/science.363.6431.1026)

- StatPearls Publishing. (2024). *Insulin resistance: Hyperinsulinemic euglycemic clamp as gold standard*. [http://www.ncbi.nlm.nih.gov/books/NBK507839/](http://www.ncbi.nlm.nih.gov/books/NBK507839/)

- U.S. Preventive Services Task Force. (2021). *Screening for prediabetes and type 2 diabetes: B recommendation for overweight and obese adults aged 35-70*. [https://www.uspreventiveservicestaskforce.org/uspstf/index.php/recommendation/screening-for-prediabetes-and-type-2-diabetes](https://www.uspreventiveservicestaskforce.org/uspstf/index.php/recommendation/screening-for-prediabetes-and-type-2-diabetes)
