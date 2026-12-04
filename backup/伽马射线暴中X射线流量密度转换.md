# X-ray Flux to Flux Density Conversion

## 1. General Formula

假设 X 射线光子能谱为单一幂律分布：

$$
N(E) \propto E^{-\Gamma},
$$

其中 $\Gamma$ 为光子指数（photon index）。

对应的能量流量密度为

$$
F_E(E) \propto E^{1-\Gamma}.
$$

在能段 $[E_1,E_2]$ 内的积分能量流量为

$$
F_X = \int_{E_1}^{E_2} F_E(E)\,\mathrm{d}E.
$$

参考能量 $E_0$ 处的频率流量密度为

$$
\boxed{
F_\nu(E_0) = 4.13567 \times 10^8
\begin{cases}
\displaystyle
\frac{F_X(2-\Gamma)E_0^{1-\Gamma}}
{E_2^{2-\Gamma}-E_1^{2-\Gamma}},
& \Gamma \neq 2, \\
\displaystyle
\frac{F_X}{E_0\ln(E_2/E_1)},
& \Gamma = 2.
\end{cases}
}
$$

### Parameters

| Symbol | Description | Unit |
| :--- | :--- | :--- |
| $F_X$ | Integrated energy flux | $erg~cm^{-2}~s^{-1}$ |
| $\Gamma$ | Photon index | Dimensionless |
| $E_1$ | Lower energy bound | keV |
| $E_2$ | Upper energy bound | keV |
| $E_0$ | Reference energy | keV |
| $F_\nu(E_0)$ | Flux density at $E_0$ | mJy |

## 2. Derivation and Dimensional Analysis

### 2.1 Energy flux density

当 $\Gamma \neq 2$ 时，

$$
F_E(E_0) =
\frac{F_X(2-\Gamma)E_0^{1-\Gamma}}
{E_2^{2-\Gamma}-E_1^{2-\Gamma}}.
$$

当 $\Gamma = 2$ 时，

$$
F_E(E_0) =
\frac{F_X}{E_0\ln(E_2/E_1)}.
$$

量纲分析：

$$
\begin{aligned}
[F_E]
&= [F_X]\frac{[E]^{1-\Gamma}}{[E]^{2-\Gamma}} \\
&= \mathrm{erg~cm^{-2}~s^{-1}~keV^{-1}}.
\end{aligned}
$$

### 2.2 Frequency flux density

根据普朗克关系，

$$
E = h\nu,
$$

以及

$$
F_E\,\mathrm{d}E = F_\nu\,\mathrm{d}\nu,
$$

可得

$$
F_\nu = F_E\frac{\mathrm{d}E}{\mathrm{d}\nu}
= hF_E,
$$

其中普朗克常数为

$$
h = 4.135667696 \times 10^{-18}
\ \mathrm{keV~s}.
$$

量纲分析：

$$
\begin{aligned}
[F_\nu]
&= [h][F_E] \\
&= \mathrm{keV\,s}
\times \mathrm{erg\,cm^{-2}\,s^{-1}\,keV^{-1}} \\
&= \mathrm{erg~cm^{-2}~s^{-1}~Hz^{-1}}.
\end{aligned}
$$

### 2.3 Conversion to mJy

由于

$$
1\ \mathrm{Jy}
= 10^{-23}
\ \mathrm{erg~cm^{-2}~s^{-1}~Hz^{-1}},
$$

因此

$$
1\ \mathrm{mJy}
= 10^{-26}
\ \mathrm{erg~cm^{-2}~s^{-1}~Hz^{-1}}.
$$

转换系数为

$$
\frac{4.135667696\times10^{-18}}{10^{-26}}
= 4.135667696\times10^8.
$$

最终得到数值转换关系：

$$
\boxed{
F_\nu\,[\mathrm{mJy}]
= 4.135667696\times10^8
F_E\,[\mathrm{erg~cm^{-2}~s^{-1}~keV^{-1}}]
}
$$

## 3. Conversion Factors

以下转换系数均对应输入的 $F_E$ 单位为
$\mathrm{erg~cm^{-2}~s^{-1}~keV^{-1}}$。

| Output unit of $F_\nu$ | Conversion factor |
| :--- | ---: |
| erg cm$^{-2}$ s$^{-1}$ Hz$^{-1}$ | $4.13567\times10^{-18}$ |
| Jy | $4.13567\times10^5$ |
| mJy | $4.13567\times10^8$ |
| $\mu$Jy | $4.13567\times10^{11}$ |
| nJy | $4.13567\times10^{14}$ |

## 4. Notes

- 上述公式适用于单一幂律光子能谱。
- 所有光子能量均以 keV 为单位。
- 光子指数 $\Gamma$ 与能谱指数 $\beta$ 的关系为
  $\beta = \Gamma - 1$，其中 $F_\nu \propto \nu^{-\beta}$。
- 若输入为未吸收积分能量流量（unabsorbed flux），
  则输出为未吸收流量密度（unabsorbed flux density）。
- 当 $\Gamma = 2$ 时，应采用对数积分形式。
- 当 $\Gamma$ 非常接近 2 时，需注意数值计算的稳定性。
- 对于 GRB 多波段余晖分析，通常取 $E_0=1$ keV。
- 对于 CPL、Band function 和 broken power law 等
  非单一幂律能谱，需要根据相应的能谱模型重新计算。

