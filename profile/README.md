<div align="center">

<img src="https://viterbi-web.usc.edu/~yzhao010/images/fortis/fortis-symbol.png" alt="" width="64">

# FORTIS Lab at USC

**Foundations of Oversight, Robustness, and Trust in Intelligent Systems**

[University of Southern California](https://viterbi-web.usc.edu/~yzhao010/lab.html) · Computer Science · Led by [Yue Zhao](https://github.com/yzhao062)

[Our team](https://viterbi-web.usc.edu/~yzhao010/lab.html#our-team) · [Papers](https://viterbi-web.usc.edu/~yzhao010/publications.html) · [Code](#research-and-code) · [Join the lab](#join-the-lab)

</div>

We study how to **audit AI agents**, how people and agents **adapt to each other**, and how to **detect anomalies** when labels are scarce.

## Meet Our PhD Students

Each student’s question links to one of their first-author papers.

<table>
  <tr>
    <td align="center" width="50%"><a href="https://JetRichardLee.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/JiateLi.webp" width="72" alt=""><br><strong>Jiate Li</strong></a><p><a href="https://arxiv.org/abs/2602.00364">Can an attack hide a document from search?</a></p></td>
    <td align="center" width="50%"><a href="https://lili0415.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/lili.jpg" width="72" alt=""><br><strong>Shawn Li</strong></a><p><a href="https://viterbi-web.usc.edu/~yzhao010/fortis-benchmark.html">Which permissions does an agent really need?</a></p></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="https://scholar.google.com/citations?user=RBTCmEkAAAAJ"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/YiNian.webp" width="72" alt=""><br><strong>Yi Nian</strong></a><p><a href="https://viterbi-web.usc.edu/~yzhao010/auditable-agents.html">What makes an AI agent auditable?</a></p></td>
    <td align="center" width="50%"><a href="https://yqin43.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/qin.webp" width="72" alt=""><br><strong>Yuehan Qin</strong></a><p><a href="https://arxiv.org/abs/2606.02976">What should an agent recall as preferences change?</a></p></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="https://xzx34.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/zixiang.webp" width="72" alt=""><br><strong>Zixiang Xu</strong></a><p><a href="https://arxiv.org/abs/2505.23713">Can models infer motives in a social interaction?</a></p></td>
    <td align="center" width="50%"><a href="https://raymondy.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/tiankai.webp" width="72" alt=""><br><strong>Tiankai Yang</strong></a><p><a href="https://arxiv.org/abs/2604.01350">Can one user’s data affect another user’s results?</a></p></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="https://weiyang930.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/wei.webp" width="72" alt=""><br><strong>Wei Yang</strong></a><p><a href="https://arxiv.org/abs/2610.11345">Can one model learn to write better tasks for another?</a></p></td>
    <td align="center" width="50%"><a href="https://aihemaotai.github.io/"><img src="https://viterbi-web.usc.edu/~yzhao010/images/others/Chenxiao.webp" width="72" alt=""><br><strong>Chenxiao Yu</strong></a><p><a href="https://arxiv.org/abs/2601.05437">How do language models represent moral judgments?</a></p></td>
  </tr>
</table>

Wei Yang is co-advised by Yue Zhao, [Jesse Thomason](https://jessethomason.com/) and [Xuezhe Ma](https://xuezhemax.github.io/).

## Master’s and Undergraduate Projects

| First author | Project and research question |
| :--- | :--- |
| [Haiyue Zhang](https://headyzhang.github.io)<br>Master’s | [Agent Audit](https://github.com/HeadyZhang/agent-audit) · Can we spot security risks in an agent’s code before it runs? |
| [Aojie (Justin) Yuan](https://aojieyuan.com)<br>Master’s | [Aegis](https://github.com/Justin0504/Aegis) · Which tool calls should a firewall block or send for approval? |
| [Ojas Nimase](https://ojasnimase.com/)<br>Undergraduate | [GEO-Bench](https://github.com/glad-lab/geobench) · How effective are attacks on rankings produced by language models, and can we detect them? |

[More student researchers](https://viterbi-web.usc.edu/~yzhao010/lab.html#current-members) · [PhD alumni](https://viterbi-web.usc.edu/~yzhao010/lab.html#phd-alumni) · [Former researchers](https://viterbi-web.usc.edu/~yzhao010/lab.html#past-members-heading)

## Research and Code

### [The Auditable AI Ecosystem](https://viterbi-web.usc.edu/~yzhao010/#ecosystem)

**Did an agent use more permissions than it needed?** Shawn Li and colleagues built the [FORTIS benchmark](https://github.com/lili0415/FORTIS-Benchmark) to test this question. [GRADE](https://github.com/yzhao062/grade) reconstructs dependencies between actions, and [CatchBench](https://github.com/yzhao062/catchbench) tests when an auditor could catch a failure.

### [The Social Development of AI Agents](https://viterbi-web.usc.edu/~yzhao010/#social-development)

**Can a team pass a habit on to a new assistant?** In this new direction, we ask what an agent learns from people and how it changes their behavior in return. Try the [thought experiment](https://viterbi-web.usc.edu/~yzhao010/#social-development) or explore [SocialMaze](https://github.com/xzx34/SocialMaze), a benchmark for social reasoning by Zixiang Xu and colleagues.

### [The Anomaly Detection Ecosystem](https://viterbi-web.usc.edu/~yzhao010/#anomaly-detection)

**How do we find outliers and choose a detector with few or no labels?** These repositories pair code with the papers behind it.

| Code and first authors | Research question and paper |
| :--- | :--- |
| [**AD-AGENT**](https://github.com/USC-FORTIS/AD-AGENT)<br>Tiankai Yang | Can agents build an anomaly detection pipeline from a plain-language request? <br>[IJCNLP-AACL Findings 2025](https://arxiv.org/abs/2505.12594) |
| [**AD-LLM**](https://github.com/USC-FORTIS/AD-LLM)<br>Tiankai Yang and Yi Nian (equal contribution) | Can language models detect outliers, augment data or select detectors? <br>[ACL Findings 2025](https://arxiv.org/abs/2412.11142) |
| [**NLP-ADBench**](https://github.com/USC-FORTIS/NLP-ADBench)<br>[Yuangang Li](https://yuangang.me/) (alumnus) | How well do anomaly detectors work on text? <br>[EMNLP Findings 2025](https://arxiv.org/abs/2412.04784) |

## Join the Lab

- **[PhD applicants](https://viterbi-web.usc.edu/~yzhao010/lab.html#phd-applicants)** can find current openings and application instructions on the lab page.
- **[Research assistants and interns](https://viterbi-web.usc.edu/~yzhao010/lab.html#ra-intern-applicants)** can contact a [PhD student](https://viterbi-web.usc.edu/~yzhao010/lab.html#current-phd-members) whose research interests them or use the form on the lab page.

[Lab website](https://viterbi-web.usc.edu/~yzhao010/lab.html) · [CSCI 566, Deep Learning and its Applications (Fall 2026)](https://usc-fortis.github.io/CSCI566-F26/) · [General inquiries](mailto:fortis@usc.edu)
