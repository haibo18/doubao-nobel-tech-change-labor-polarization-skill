# Technological Change, Automation and Labor-Market Polarization: Task-Biased Technical Change, Routine-Task Substitution and Employment Structure

- Date: 2026-12-04 15:09 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Computers, industrial robots and artificial intelligence have progressively reshaped the task content of jobs. The earlier skill-biased technical change (SBTC) framework mainly distinguishes high-skill from low-skill labor. Autor, Levy and Murnane (2003, Quarterly Journal of Economics 118(4):1279–1333) proposed a task model: computer capital substitutes for routine cognitive and routine manual tasks that can be carried out by following explicit rules, while complementing nonroutine tasks requiring problem solving and complex communication. Using task-input data from 1960 to 1998, they found that computerization was associated with reduced labor input of routine tasks and increased labor input of nonroutine cognitive tasks; these task shifts explain about 60 percent of the estimated relative demand shift favoring college labor between 1970 and 1998.

At the employment-structure level, Goos and Manning documented for Britain a polarization of work into high-wage "lovely jobs" and low-wage "lousy jobs," with a shrinking middle of routine middle-income occupations. Autor, Dorn and Hanson (2013, American Economic Review) studied U.S. local labor markets and found that rising import exposure was associated with higher unemployment, lower labor-force participation and declining wages; the employment decline was concentrated in manufacturing, and the shock accounts for about one third of the aggregate decline in U.S. manufacturing employment between 1990 and 2007. Unemployment insurance, disability and income-support transfers rose, but fell far short of offsetting the wage losses.

## Proposition

Within a task-based model of production, characterize how a technology shock changes labor demand across task types (routine cognitive, routine manual, nonroutine cognitive, nonroutine manual), and in turn affects employment shares and the wage distribution. The open question is the long-run compensation mechanism between technological substitution, new-task creation and labor reallocation, and how polarization varies across institutions and labor-market conditions. This repository records the open proposition only as a Lean 4 placeholder; it is not a proved result.

## Expected Contribution

If these mechanisms are clarified further, they can provide task-level evidence for education and training, re-employment, social protection, and industrial and regional policy. They also help interpret how robots and generative AI affect job structure, income distribution and the polarization of labor demand.

## Limits and Risks

- Technology and trade shocks are hard to separate empirically; conclusions depend on identification strategy and data definitions.
- Polarization looks different across countries, industries and institutional settings, so cross-border extrapolation requires caution.
- Over the long run, new technologies create new jobs; the scale and speed of the compensation mechanism remain an open evidence question.
- The model simplifies task heterogeneity, human-capital accumulation and firm-level organizational adjustment.
- This repository does not predict any prize and does not represent original research conclusions.

## References

- Autor, D. H., Levy, F., Murnane, R. J. (2003). The Skill Content of Recent Technological Change: An Empirical Exploration. Quarterly Journal of Economics, 118(4), 1279–1333. DOI: 10.1162/003355303322552801. https://academic.oup.com/qje/article-abstract/118/4/1279/1925105
- Same paper PDF (MIT Department of Economics): https://economics.mit.edu/sites/default/files/publications/the%20skill%20content%202003.pdf
- NBER Working Paper 8337 (2001): https://www.nber.org/papers/w8337
- Autor, D., Dorn, D., Hanson, G. (2013). The China Syndrome: Local Labor Market Effects of Import Competition in the United States. American Economic Review (NBER working-paper version): https://www.nber.org/conf_papers/f56532/f56532.pdf
- Goos, M., Manning, A. Lousy and Lovely Jobs: the Rising Polarization of Work in Britain: http://www.shturl.cc/fe4834bb363bc192e4ebec65435d94573
- Chinese review: automation, robot substitution and labor-market polarization (Peking University HSBC Finance Institute): https://hfri.phbs.pku.edu.cn/info/1831/18091.htm
- Generative AI and the structural differentiation of firm labor demand (Shanghai University of Finance and Economics journal): https://qks.sufe.edu.cn/J/CDXB/Article/Details/A0q1Upsb7H-8Z7I-n4ce-FutC-yuaG7oZhZBuh/CN

## Repository Structure

- `README.md`: Chinese abstract (this file's Chinese counterpart).
- `README.en.md`: English version aligned section by section with the Chinese README.
- `Topic.lean`: Lean 4 open-proposition placeholder (namespace `NobelDaily`; `sorry` marks an open goal).
- `lakefile.toml`: Lake project configuration; default target and library name `NobelDaily`.
- `lean-toolchain`: pinned Lean 4 toolchain version.
- `.gitignore`: ignores build artifacts and manifest files.
- `CHANGELOG.md`: version history (bilingual).

## Honesty Boundary and License

"Nobel-track candidate" is a selection judgment based on public research visibility, influence and existing scholarly recognition. It is not a prize prediction and does not represent original research, economic or policy conclusions. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not mean a proof is complete. No credentials or secrets are stored in this repository.

This repository is released under the Apache-2.0 license; third-party literature cited above remains governed by its original sources.
