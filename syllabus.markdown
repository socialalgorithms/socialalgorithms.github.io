---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
title: "Yale Social Algorithms"
---

## NOTE (November 30, 2026): This page primarly still reflects the syllabus for the Spring 2026 course. The 2027 syllabus in progress, and will include substantial changes, in keeping with the changing nature of data science in the age of AI. This note will be removed when the syllabus is finalized.

## Week 1 -- Introduction, social data (M 1/12, W 1/14) ##

Introduction:
- Hofman et al. (2021) [Integrating explanation and prediction in computational social science](https://www.nature.com/articles/s41586-021-03659-0), Nature.
- Wagner et al. (2021) [Measuring algorithmically infused societies](https://www.nature.com/articles/s41586-021-03666-1), Nature.
- Abebe et al. (2020) [Roles for Computing in Social Change](https://arxiv.org/abs/1912.04883), FAccT.
- Eddy (2005) [Antedisciplinary Science](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.0010006), PLOS Comp Bio.

Social science in the age of "big data":
- Salganik (2017) Bit by Bit, [Chapter 2-4](https://www.bitbybitbook.com/en/1st-ed/preface/).
- Goel et al. (2010) [Predicting consumer behavior with Web search](https://www.pnas.org/doi/10.1073/pnas.1005962107), PNAS.
- Choi, Varian (2012) [Predicting the Present with Google Trends](https://people.ischool.berkeley.edu/~hal/Papers/2011/ptp.pdf), The Economic Record.
- Kleinberg et al. (2015) [Prediction Policy Problems](https://www.cs.cornell.edu/home/kleinber/aer15-prediction.pdf), AER. 

## Week 2 -- Observational data, causal inference (No Monday class, W 1/21, F 1/23) ##

Surveys and post-stratification
- Wang et al. (2015) [Forecasting elections with non-representative polls](https://5harad.com/papers/forecasting-with-nonrepresentative-polls.pdf), International Journal of Forecasting.
- Gelman et al. (2016) [The Mythical Swing Voter](https://5harad.com/papers/swingers.pdf), QJPS.
- Rosenzweig et al. (2025) [Survey sampling in the Global South using Facebook advertisements](https://www.cambridge.org/core/journals/political-science-research-and-methods/article/survey-sampling-in-the-global-south-using-facebook-advertisements/C1DE0539EB2CC5C395C18F4B9DB5613B), Political Science Research and Methods.
- Westwood (2025) [The potential existential threat of large language models to online survey research](https://www.pnas.org/doi/10.1073/pnas.2518075122), PNAS. 

The second meeting with be a high-level discussion about the design and evaluation of a recommendation system.

## Week 3 -- Networks and recommendations (M 1/26, W 1/28) ##

Diffusion cascades, true and false news:
- Friggeri et al. (2014) [Rumor cascades](https://ojs.aaai.org/index.php/ICWSM/article/view/14559), ICWSM.
- Goel et al. (2016) [The Structural Virality of Online Diffusion](https://5harad.com/papers/twiral.pdf), Management Science.
- Vosoughi et al. (2018) [The spread of true and false news online](https://www.science.org/doi/10.1126/science.aap9559), Science.
- Allen et al. (2020) [Evaluating the fake news problem at the scale of the information ecosystem](https://www.science.org/doi/10.1126/sciadv.aay3539), Science Advances.
- Hosseinmardi et al. (2021) [Examining the consumption of radical content on YouTube](https://www.pnas.org/doi/abs/10.1073/pnas.2101967118), PNAS.
- Juul, Ugander (2022) [Comparing information diffusion mechanisms by matching on cascade size](https://www.pnas.org/doi/10.1073/pnas.2100786118), PNAS.

Friend recommendation:
- Ugander et al. (2012) [Structural Diversity in Social Contagion](https://www.pnas.org/doi/10.1073/pnas.1116502109), PNAS.
- Zignani et al. (2014) [Link and Triadic Closure Delay: Temporal Metrics for Social Network Dynamics](https://ojs.aaai.org/index.php/ICWSM/article/view/14507), ICWSM.
- Su, Sharma, Goel (2016) [The Effect of Recommendations on Network Structure](https://5harad.com/papers/wtf.pdf), WWW.
- Su et al. (2020) [An Experimental Study of Structural Diversity in Social Networks](https://ojs.aaai.org/index.php/ICWSM/article/view/7332), ICWSM.

Weak ties:
- Granovetter (1973) [The Strength of Weak Ties](https://www.cs.cmu.edu/~jure/pub/papers/granovetter73ties.pdf), AJS.
- Granovetter (1983) [The Strength of Weak Ties: A Network Theory Revisited](http://www.sietmanagement.fr/wp-content/uploads/2016/04/Granovetter-1983.pdf), Sociological Theory.
- Gee, Jones, Burke (2017) [Social Networks and Labor Markets: How Strong Ties Relate to Job Finding on Facebook's Social Network](https://www.journals.uchicago.edu/doi/10.1086/686225), J Labor Economics.
- Gee et al. (2017) [The paradox of weak ties in 55 countries](https://www.sciencedirect.com/science/article/pii/S0167268116302864), Journal of Economic Behavior & Organization.
- Rajkumar et al. (2022) [A causal test of the strength of weak ties](https://www.science.org/doi/10.1126/science.abl4476), Science.
- Jahani et al. (2023) [Long ties, disruptive life events, and economic prosperity](https://www.pnas.org/doi/10.1073/pnas.2211062120), PNAS.

## Week 4 -- Product/media recommendations (M 2/2, W 2/4) ##

- Fleder, Hosanagar (2009) [Blockbuster culture's next rise or fall: The impact of recommender systems on sales diversity](https://pubsonline.informs.org/doi/10.1287/mnsc.1080.0974), Management Science.
- Kaptein, Eckles (2010) [Selecting effective means to any end: futures and ethics of persuasion profiling](https://dl.acm.org/doi/10.1007/978-3-642-13226-1_10), Proceedings of the 5th international conference on Persuasive Technology.
- Dandekar, Goel, Lee (2013) [Biased assimilation, homophily, and the dynamics of polarization](https://www.pnas.org/doi/10.1073/pnas.1217220110), PNAS.
- Abdollahpouri, Burke, Mobasher (2017) [Controlling popularity bias in learning-to-rank recommendation](https://dl.acm.org/doi/10.1145/3109859.3109912), RecSys.
- Chaney, Stewart, Engelhardt (2018) [How Algorithmic Confounding in Recommendation Systems Increases Homogeneity and Decreases Utility](https://dl.acm.org/doi/10.1145/3240323.3240370), RecSys.
- Anderson et al. (2020) [Algorithmic Effects on the Diversity of Consumption on Spotify](https://dl.acm.org/doi/10.1145/3366423.3380281), WWW.
- Agan, Davenport, Ludwig, Mullainathan (2023) [Automating automaticity: How the context of human choice affects the extent of algorithmic bias](https://www.nber.org/papers/w30981), NBER working paper.
- Kleinberg, Raghavan, Mullainathan (2022) [The Challenge of Understanding What Users Want: Inconsistent Preferences and Engagement Optimization](https://dl.acm.org/doi/10.1145/3490486.3538580), EC.
- Chen et al. (2023) [Subscriptions and external links help drive resentful users to alternative and extremist YouTube channels](https://www.science.org/doi/10.1126/sciadv.add8080), Science Advances.
- Hosseinmardi et al. (2024) [Causally estimating the effect of YouTube's recommender system using counterfactual bots](https://www.pnas.org/doi/10.1073/pnas.2313377121), PNAS.
- Higley et al. (2022) [Building and Deploying a Multi-Stage Recommender System with Merlin](https://dl.acm.org/doi/10.1145/3523227.3551468), RecSys Demonstration track.

## Week 5 -- Search engines (M 2/9, W 2/11) ##

- Chakrabarti, Frieze, Vera (2005) [The influence of search engines on preferential attachment](https://dl.acm.org/doi/10.5555/1070432.1070533), SODA.
- Salganik, Dodds, Watts (2006) [Experimental Study of Inequality and Unpredictability in an Artificial Cultural Market](https://www.science.org/doi/10.1126/science.1121066), Science.
- Fortunato et al. (2006) [Topical interests and the mitigation of search engine bias](https://www.pnas.org/doi/10.1073/pnas.0605525103), PNAS.
- Goel et al. (2010) [Anatomy of the long tail: ordinary people with extraordinary tastes](https://dl.acm.org/doi/10.1145/1718487.1718513), WSDM.
- Brynjolfsson, Hu, Simester (2011) [Goodbye pareto principle, hello long tail: The effect of search costs on the concentration of product sales](https://pubsonline.informs.org/doi/10.1287/mnsc.1110.1371), Management Science.
- White, Horvitz (2009) [Cyberchondria: Studies of the escalation of medical concerns in Web search](https://dl.acm.org/doi/10.1145/1629096.1629101), ACM Transactions on Information Systems.
- White, Horvitz (2015) [Belief Dynamics and Biases in Web Search](https://dl.acm.org/doi/10.1145/2746229), ACM Transactions on Information Systems.
- Williams-Ceci, Macy, Naaman (2023) [Trustworthiness Evaluations of Search Results: The Impact of Rank and Misinformation](https://arxiv.org/abs/2309.11029), arXiv.
- Robertson et al. (2023) [Users choose to engage with more partisan news than they are exposed to on Google Search](https://www.nature.com/articles/s41586-023-06078-5), Nature.
- Wan et al. (2025) [Searching for Elected Officials: Google's Prioritization of Political Information](https://journalqd.org/article/view/9484), JQD:DM.


## Week 6 -- Feed algorithms (M 2/16, W 2/18) ##
Guest lecture: Prof. Jamie Tucker-Foltz, Yale SOM (2/18)

- Bakshy et al. (2012) [The role of social networks in information diffusion](https://dl.acm.org/doi/10.1145/2187836.2187907), WWW.
- Bernstein et al. (2013) [Quantifying the invisible audience in social networks](https://dl.acm.org/doi/10.1145/2470654.2466181), CHI.
- Bakshy, Messing, Adamic (2015) [Exposure to ideologically diverse news and opinion on Facebook](https://www.science.org/doi/10.1126/science.aaa1160), Science.
- Flaxman, Goel, Rao (2016) [Filter Bubbles, Echo Chambers, and Online News Consumption](https://academic.oup.com/poq/article/80/S1/298/2223402), Public Opinion Quarterly.
- Bail et al. (2018) [Exposure to opposing views on social media can increase political polarization](https://www.pnas.org/doi/10.1073/pnas.1804840115), PNAS.
- Huszar et al. (2021) [Algorithmic amplification of politics on Twitter](https://www.pnas.org/doi/10.1073/pnas.2025334119), PNAS.
- Jia et al. (2024) [Embedding Democratic Values into Social Media AIs via Societal Objective Functions](https://dl.acm.org/doi/10.1145/3637363), CSCW.
- Piccardi et al. (2025) [Social Media Algorithms Can Shape Affective Polarization via Exposure to Antidemocratic Attitudes and Partisan Animosity](https://www.science.org/doi/10.1126/science.adu5584), Science.
- Twitter (2023) [Twitter recommendation algorithm](https://github.com/twitter/the-algorithm), Github.
- X (2025) [X For You Feed Algorithm](https://github.com/xai-org/x-algorithm), Github.

Algorithm aversion:
- Dietvorst, Simmons, Massey (2014) [Algorithm aversion: People erroneously avoid algorithms after seeing them err](https://psycnet.apa.org/record/2014-20962-001), Journal of Experimental Psychology.
- Dietvorst, Simmons, Massey (2016) [Overcoming Algorithm Aversion: People Will Use Imperfect Algorithms If They Can (Even Slightly) Modify Them](https://pubsonline.informs.org/doi/10.1287/mnsc.2016.2643), Management Science.
- Vaccaro et al. (2017) [The Illusion of Control: Placebo Effects of Control Settings](https://dl.acm.org/doi/10.1145/3025453.3025985), CHI.


## Week 7 -- Content moderation (M 2/23, W 2/25) ##

- Crawford, Gillespie (2016) [What is a flag for? Social media reporting tools and the vocabulary of complaint](https://journals.sagepub.com/doi/10.1177/1461444814543163), New Media & Society.
- Gillespie (2021) [Custodians of the Internet platforms, content moderation, and the hidden decisions that shape social media](https://yalebooks.yale.edu/book/9780300261028/custodians-of-the-internet/), Yale University Press.

Birdwatch aka Community Notes:
- Wojcik et al. (2022) [Birdwatch: Crowd Wisdom and Bridging Algorithms can Inform Understanding and Reduce the Spread of Misinformation](https://arxiv.org/abs/2210.15723), arXiv.
- Allen, Martel, Rand (2022) [Birds of a feather don't fact-check each other: Partisanship and the evaluation of news in Twitter's Birdwatch crowdsourced fact-checking program](https://dl.acm.org/doi/10.1145/3491102.3502040), CHI.
- De et al. (2025) [Supernotes: Driving Consensus in Crowd-Sourced Fact-Checking](https://dl.acm.org/doi/10.1145/3589334.3645358), WWW.
- Slaughter et al. (2025) [Community notes reduce engagement with and diffusion of false information online](https://www.pnas.org/doi/10.1073/pnas.2503413122), PNAS.
- Li et al. (2025) [Scaling Human Judgment in Community Notes with LLMs](https://tsjournal.org/index.php/jots/article/view/115), Journal of Online Trust and Safety.
- Vraga (2025) [Understanding the strengths and limitations of community-based responses to misinformation](https://www.pnas.org/doi/10.1073/pnas.2524004122), PNAS.
- Renault, Mosleh, Rand (2026) [@Grok Is This True? LLM-Powered Fact-Checking on Social Media](https://osf.io/preprints/psyarxiv/85quw_v2), pre-print.


Misinformation:
- Pennycook et al. (2021) [Shifting attention to accuracy can reduce misinformation online](https://www.nature.com/articles/s41586-021-03344-2), Nature.
- Martel, Allen, Rand (2023) [Crowds Can Effectively Identify Misinformation at Scale](https://journals.sagepub.com/doi/10.1177/17456916231190388), Perspectives on Psychological Science.
- Maldita (2025) [Faster, trusted, and more useful: The impact of fact-checkers in X's Community Notes](https://maldita.es/wp-content/uploads/2025/01/WhitePaper_ENG.pdf).
- Allen, Watts, Rand (2024) [Quantifying the impact of misinformation and vaccine-skeptical content on Facebook](https://www.science.org/doi/10.1126/science.adl3819), Science.
- Vranic et al. (2025) [Global Claims: A Multilingual Dataset of Fact-Checked Claims with Veracity, Topic, and Salience Annotations](https://arxiv.org/abs/2501.03697), DHOW.

## Week 8 -- Holistic effects (M 3/2, W 3/4) ##
Guest lecture: Dr. Stephen Ragain, Reddit (3/2)

- Allcott et al. (2020) [The Welfare Effects of Social Media](https://www.aeaweb.org/articles?id=10.1257/aer.20190658), AER.
- Levy (2021) [Social Media, News Consumption, and Polarization: Evidence from a Field Experiment](https://www.aeaweb.org/articles?id=10.1257/aer.20191777), AER.
- Munger (2021) [Facebook is other people](https://www.cambridge.org/core/elements/generation-like/39B2C99D8D43F6EB9EE8314C28AE0F38).
- Törnberg (2022) [How digital media drive affective polarization through partisan sorting](https://www.pnas.org/doi/10.1073/pnas.2207159119), PNAS.
- Allcott et al. (2024) [The effects of Facebook and Instagram on the 2020 election: A deactivation experiment](https://www.pnas.org/doi/10.1073/pnas.2321584121), PNAS.
- Allcott et al. (2025) [The Effect of Deactivating Facebook and Instagram on Users' Emotional State](https://www.nber.org/papers/w33697), NBER Working Paper.
- Haidt, Bail (2022-2024?) [Social Media and Political Dysfunction: A Collaborative Review](https://docs.google.com/document/d/1w-poN1JRG7vyPFzt-w3N4c8SzYE1a9fLEb4V8JY5_m8/edit), Google doc.

## (Spring Break) ##

## Week 9 -- Network effects and interventions (M 3/23, W 3/25) ##

- Dodds, Watts (2007) [Influentials, Networks, and Public Opinion Formation](https://academic.oup.com/jcr/article/34/4/441/1789920), J Consumer Research.
- Kempe, Kleinberg, Tardos (2003) [Maximizing the spread of influence through a social network](https://dl.acm.org/doi/10.1145/956750.956769), KDD.
- Centola, Macy (2007) [Complex contagions and the weakness of long ties](https://www.jstor.org/stable/10.1086/521848), AJS.
- Centola (2010) [The spread of behavior in an online social network experiment](https://www.science.org/doi/10.1126/science.1185231), Science.
- Centola (2011) [An experimental study of homophily in the adoption of health behavior](https://www.science.org/doi/10.1126/science.1207055), Science.
- Aral, Muchnik, Sundararajan (2009) [Distinguishing influence-based contagion from homophily-driven diffusion in dynamic networks](https://www.pnas.org/doi/10.1073/pnas.0908800106), PNAS.
- Muchnik, Taylor, Aral (2013) [Social Influence Bias: A Randomized Experiment](https://www.science.org/doi/10.1126/science.1240466), Science.

Diffusion studies:
- Banerjee et al. (2013) [The Diffusion of Microfinance](https://www.science.org/doi/abs/10.1126/science.1236498), Science.
- Chami et al. (2017) [Diffusion of treatment in social networks and mass drug administration](https://www.nature.com/articles/s41467-017-01499-z), Nature Comms.
- Beaman et al. (2021) [Can Network Theory-Based Targeting Increase Technology Adoption?](https://www.aeaweb.org/articles?id=10.1257/aer.20200295), AER.

Nomination targetting:
- Pastor-Satorras, Vespignani (2002) [Immunization of complex networks](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.65.036104), PRE.
- Christakis, Fowler (2010) [Social network sensors for early detection of contagious outbreaks](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0012948), PLOS One.
- Kim et al. (2015) [Social network targeting to maximise population behaviour change: a cluster randomised controlled trial](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(15)60095-2/fulltext), The Lancet.
- Chin, Eckles, Ugander (2022) [Evaluating stochastic seeding strategies in networks](https://pubsonline.informs.org/doi/10.1287/mnsc.2021.3963), Management Science.

Friendship paradox:
- Feld (1991) [Why your friends have more friends than you do](https://www.jstor.org/stable/2781907), American Journal of Sociology.
- Ugander et al. (2011) [The Anatomy of the Facebook Social Graph](https://arxiv.org/abs/1111.4503), arXiv.
- Kooti, Hodas, Lerman (2014) [Network Weirdness: Exploring the Origins of Network Paradoxes](https://doi.org/10.1609/icwsm.v8i1.14543), ICWSM.
- Lerman et al. (2016) [The Majority Illusion in Social Networks](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0147617), PLOS One.
- Stewart et al. (2019) [Information gerrymandering and undemocratic decisions](https://www.nature.com/articles/s41586-019-1507-6), Nature. 

## Week 10 -- AI in social environments (M 3/30, W 4/1) ##

- Lee (2016) [Learning from Tay's introduction](https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/), Microsoft blog.
- Kleinberg, Raghavan (2021) [Algorithmic monoculture and social welfare](https://www.pnas.org/doi/10.1073/pnas.2018340118), PNAS.
- Park et al. (2022) [Social Simulacra: Creating Populated Prototypes for Social Computing Systems](https://dl.acm.org/doi/10.1145/3526113.3545616), UIST.
- Park et al. (2023) [Generative Agents: Interactive Simulacra of Human Behavior](https://dl.acm.org/doi/10.1145/3586183.3606763), UIST.
- Park et al. (2024) [Generative Agent Simulations of 1,000 People](https://arxiv.org/abs/2411.10109), arXiv.

## Week 11 -- Ad targetting (M 4/6, W 4/8) ##

Tracking:
- Eckersley (2010) [How Unique Is Your Web Browser?](https://link.springer.com/chapter/10.1007/978-3-642-14527-8_1), PETS.
- Narayanan (2010) [Cookies, Supercookies and Ubercookies: Stealing the Identity of Web Visitors](https://www.cs.princeton.edu/~arvindn/talks/Privacy_W2SP_2010.pdf).
- Englehardt, Narayanan (2016) [Online Tracking: A 1-million-site Measurement and Analysis](https://dl.acm.org/doi/10.1145/2976749.2978313), SIGSAC.

Ad personalization:
- Korolova (2011) [Privacy Violations Using Microtargeted Ads: A Case Study](https://journalprivacyconfidentiality.org/index.php/jpc/article/view/594), Journal of Privacy and Confidentiality.
- Venkatadri et al. (2018) [Privacy Risks with Facebook's PII-Based Targeting: Auditing a Data Broker's Advertising Interface](https://ieeexplore.ieee.org/document/8418598), IEEE Security and Privacy.
- Kim, Barasz, John (2018) [Why Am I Seeing This Ad? The Effect of Ad Transparency on Ad Effectiveness](https://academic.oup.com/jcr/article/45/5/906/5068060), Journal of Consumer Research.
- Ali et al. (2019) [Discrimination through optimization: How Facebook's ad delivery can lead to skewed outcomes](https://dl.acm.org/doi/10.1145/3359301), CSCW.


## Week 12 -- Meta 2020 Election studies (M 4/13, W 4/15) ##

- Wagner (2023) [Independence by permission](https://www.science.org/doi/10.1126/science.adi2430), Science.
- González-Bailón et al. (2023) [Asymmetric ideological segregation in exposure to political news on Facebook](https://www.science.org/doi/10.1126/science.ade7138), Science.
- Guess et al. (2023) [Reshares on social media amplify political news but do not detectably affect beliefs or opinions](https://www.science.org/doi/10.1126/science.add8424), Science.
- Guess et al. (2023) [How do social media feed algorithms affect attitudes and behavior in an election campaign?](https://www.science.org/doi/10.1126/science.abp9364), Science.
- Nyhan et al. (2023) [Like-minded sources on Facebook are prevalent but not polarizing](https://www.nature.com/articles/s41586-023-06297-w), Nature.

Also above:
- González-Bailón et al. (2024) [The Diffusion and Reach of (Mis)Information on Facebook During the U.S. 2020 Election](https://sociologicalscience.com/articles-v11-41-1124/), Sociological Science.
- Allcott et al. (2024) [The effects of Facebook and Instagram on the 2020 election: A deactivation experiment](https://www.pnas.org/doi/10.1073/pnas.2321584121), PNAS.

## Week 13 -- Project Presentations (M 4/20, W 4/22) ##
<!--
**Tues 12/5 & Thurs 12/7**
-->

## Exam week -- Project Due (No meetings) ##
<!--
**Tues 12/12    Project reports due, 5pm PT**
-->

