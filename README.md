# Discrete Asteroid Belt & Kirkwood Gaps: Barycentric Boundary Apoptosis and $C_n$ Phase-Locking
# 離散小惑星帯とカークウッドの空隙：二重重心境界のアポトーシスと $C_n$ 位相ロック

**Author:** Moriaki Mizuno (MU-300)  
* [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25475467.svg)](https://doi.org/10.5281/zenodo.25475467)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
<br>**Parent Monograph:** [*Principal Ideal Cosmology*](https://mu-300.github.io/Principal-Ideal-Cosmology-EN/) / [『単項イデアルによる数理モデル宇宙論』](https://mu-300.github.io/Principal-Ideal-Cosmology/)  
**Related Whitepaper:** [`Solar-System-Orthogonal-Projection-Architecture`](https://github.com/MU-300/Solar-System-Orthogonal-Projection-Architecture)

---
### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ($C_n$) and orthogonal projection ($P_1 + P_2 = 1, \; P_1 P_2 = 0$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $C_n$ における離散回転および直交射影（ $P_1 + P_2 = 1, \; P_1 P_2 = 0$ ）――は、**物理単位や連続時空の計量を一切排除した純粋な無次元構造**の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ($P_1$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $P_1$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $P_2$ and discrete interference/cancellation patterns under $C_n$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $P_2$ への排出条件、および $C_n$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）



## Abstract / 要旨

**English:**  
This whitepaper formulates the discrete structure of the Main Asteroid Belt and the Kirkwood gaps strictly from pure algebraic geometry, without invoking continuous Newtonian perturbation metrics, gravitational constants, or empirical mass parameters. Within the $F_4$ 24-cell orthogonal decomposition ($P_1 + P_2 = 1, \; P_1 P_2 = 0$), the inner terrestrial domain (8-cell stability core) and the outer giant-planet domain (16-cell envelope) meet across a Sun–Jupiter double-barycentric transition boundary. Rather than coalescing into a single planetary body via $A_4$ seed closure, discrete Hurwitz lattice nodes in this boundary zone undergo *boundary apoptosis*: phase-locked principal ideals aligned with low-order rational sub-cycles of the discrete cyclic frame rate $C_{720}$ ($4:1, 3:1, 5:2, 7:3, 2:1$) are expelled into the orthogonal complement $P_2$, leaving behind sharp structural voids (Kirkwood gaps) and fragmented residual clusters in $P_1$.

**日本語：**  
本白書は、連続的なニュートン摂動計量・重力定数・経験的な質量パラメータを一切用いず、純粋代数幾何学のみからメインベルト小惑星帯およびカークウッドの空隙（Kirkwood gaps）の離散構造を定式化する。 $F_4$ 正24胞体の直交分解（ $P_1 + P_2 = 1, \; P_1 P_2 = 0$ ）において、内側の岩石惑星領域（正8胞体安定コア）と外側の巨大惑星領域（正16胞体エンベロープ）は、太陽―木星の二重重心遷移境界を挟んで接する。この境界領域の離散フルヴィッツ格子ノードは $A_4$ 種子閉包による単一惑星への凝縮を起こさず、**境界アポトーシス**へと移行する。すなわち、離散巡回フレームレート $C_{720}$ の低次有理数サブサイクル（ $4:1, 3:1, 5:2, 7:3, 2:1$ ）に位相ロックした単項イデアルが直交補空間 $P_2$ 側へ排出されることで、 $P_1$ 側に鋭い構造空隙（カークウッドの空隙）と断片化した残余クラスター（小惑星帯）が形成される。

---

## 1. Axiom of Metric-Free Formulation / 計量排除の公理

* **Dimensionless Cyclic Frame Rate ($C_n$):** Continuous orbital period $T$ and semi-major axis $a$ are excluded from the axioms. All orbital states are indexed solely by dimensionless cyclic phase ratios $\nu = p/q$ embedded in the fundamental discrete frame cycle $C_{720}$ ($24 \times 30 = 720$).
* **Post-Hoc Observational Labels:** Conventional astronomical units (AU) and orbital periods (years) are external observer yardsticks applied post-hoc and play no generative role in the algebraic model.
* **無次元巡回フレームレート（ $C_n$ ）：** 連続的な公転周期 $T$ や軌道長半径 $a$ は公理から排除される。すべての軌道状態は、基本離散フレーム周期 $C_{720}$ （ $24 \times 30 = 720$ ）に埋め込まれた無次元の巡回位相比 $\nu = p/q$ のみによって記述される。
* **観測スケールの事後性：** 天文単位（AU）や年といった従来の物理単位は外部観測者が事後的に貼り付ける「ものさし」であり、本代数モデルの生成原理には一切関与しない。

---

## 2. Sun–Jupiter Double Barycenter & Boundary Apoptosis / 太陽―木星二重重心と境界アポトーシス

1. **$F_4$ 24-Cell Orthogonal Split ($P_1 + P_2 = 1$):**  
   The inner 4 terrestrial bodies condense within the closed-shell 8-cell core ($P_1$), whereas the outer 4 giant/ice bodies occupy the expansive 16-cell envelope ($P_2$).
2. **Failure of $A_4$ Seed Closure:**  
   At the double-barycentric interface between the solar center and the Sun–Jupiter barycenter, opposing $C_n$ phase rotations prevent tetrahedral $A_4$ seed locking. Consequently, lattice nodes remain fragmented as discrete Hurwitz principal-ideal clusters rather than accreting into a single planet.

1. **$F_4$ 正24胞体の直交分離（ $P_1 + P_2 = 1$ ）：**  
   内側4つの岩石惑星は閉殻的な正8胞体コア（ $P_1$ ）に凝縮し、外側4つの巨大・氷惑星は拡張的な正16胞体エンベロープ（ $P_2$ ）を占有する。
2. **$A_4$ 種子閉包の不成立：**  
   太陽中心と太陽―木星共通重心が作る二重重心境界では、相反する $C_n$ 位相回転が正四面体 $A_4$ 種子の位相ロックを阻害する。その結果、格子ノードは単一の惑星へ集積せず、離散的なフルヴィッツ単項イデアルの断片クラスターとして残留する。

---

## 3. $C_{720}$ Rational Sub-Cycles & Kirkwood Gaps / $C_{720}$ 有理数サブサイクルとカークウッドの空隙

When a discrete node's cyclic phase ratio $\nu$ locks onto a low-order rational divisor $p/q$ of $C_{720}$, coherent phase-averaging accumulates across every sub-cycle, driving $P_2$ expulsion (void formation):

| Rational Lock ($p:q$) | Dimensionless Ratio $\nu = p/q$ | Algebraic Role in $C_{720}$ ($720 \cdot \nu$) | Projection Outcome ($P_1 + P_2 = 1$) |
| :--- | :---: | :---: | :--- |
| **$4:1$** | $1/4 = 0.2500$ | $180$ steps ($C_4$ sub-lock) | Inner boundary truncation (Hungaria edge) |
| **$3:1$** | $1/3 \approx 0.3333$ | $240$ steps ($E_8$ root count lock) | Primary deep Kirkwood void (Alinda gap) |
| **$5:2$** | $2/5 = 0.4000$ | $288$ steps ($2 \times 144$ lock) | Central deep Kirkwood void |
| **$7:3$** | $3/7 \approx 0.4286$ | $C_7$ heptagonal phase shear | Secondary narrow Kirkwood void |
| **$2:1$** | $1/2 = 0.5000$ | $360$ steps ($C_2$ antipodal inversion) | Outer boundary truncation (Hecuba gap) |

---

## 4. Discrete Phase-Locking Simulation (300-DPI Visual Proof) / 離散位相ロック・シミュレーション（300-DPI 可視化証明）

![Discrete Algebraic Model of Asteroid Belt and Kirkwood Gaps](kirkwood_gaps_discrete_projection.png)

* **Top Panel ($P_1$ Retained Clusters):** Discrete Hurwitz lattice occupancy across the $F_4$ transition window $W_{F_4}$, showing sharp structural voids carved at $4:1, 3:1, 5:2, 7:3,$ and $2:1$.
* **Bottom Panel ($P_2$ Boundary Apoptosis):** Coherent phase-locking expulsion spectrum $P_2 = 1 - P_1$ driven by low-order rational sub-cycles of $C_{720}$.
* **上段パネル（ $P_1$ 残留クラスター）：** $F_4$ 遷移ウィンドウ $W_{F_4}$ における離散フルヴィッツ格子の占有分布。 $4:1, 3:1, 5:2, 7:3, 2:1$ の位置に鋭い構造空隙が刻まれる。
* **下段パネル（ $P_2$ 境界アポトーシス）：** $C_{720}$ の低次有理数サブサイクルによって駆動される位相ロック排出スペクトル $P_2 = 1 - P_1$ 。
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling. （階層間同型性：次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

> **Note on Simulation Visualization / シミュレーション描画に関する注記:**  
> * **Top Panel (Blue Bars & Black Line):** While the blue bars (`Retained P1 Principal-Ideal Clusters`) represent a discrete distribution binned on $C_{720}$, the overlaid black curve (`Orthogonal Projection Envelope`) is drawn as a continuous visual guide.  
> * **Bottom Panel (Red Peaks):** The sharp peaks at `4:1`, `3:1`, `5:2`, `7:3`, and `2:1` are rendered as smooth continuous curves (interpolated profiles) for visual clarity rather than strictly discrete impulses.  
> * **上段パネル（青い棒グラフ＋黒い線）：** 青い棒（`Retained P1 Principal-Ideal Clusters`）は $C_{720}$ 上の離散分布ですが、その上をなぞる黒い包絡線（`Orthogonal Projection Envelope`）は視覚補助として連続線で重ね書きしています。  
> * **下段パネル（赤い山と塗りつぶし）：** `4:1`、`3:1`、`5:2`、`7:3`、`2:1` の共鳴ピークは、構造を分かりやすくするため、厳密な離散パルスではなく滑らかな連続曲線として補間描画しています。
---

## License / ライセンス
Dedicated to the public domain under **CC0 1.0 Universal (CC0 1.0)**.
