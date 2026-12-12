*Tutorial "Exercises: Continuous-Time Market" (14 esercizi). Tutti hanno lo stesso testo di partenza:* "Consider a Black–Scholes market with the riskless security $B(t)=e^{\delta t}$ and the lognormal risky security $S$ with drift $\mu$ and volatility $\sigma$ under the historical probability $P$." *Qui scriviamo $r$ al posto di $\delta$. Le soluzioni sono scritte passo per passo in italiano. Ricorda le formule che servono quasi sempre:*

> **Kit di base.**
> - Sotto $P$: $S(T)=S(t)\,e^{(\mu-\frac{\sigma^2}{2})(T-t)+\sigma(W^P(T)-W^P(t))}$; sotto $Q$ lo stesso con $r$ al posto di $\mu$.
> - Cambio di Brownian motion (Girsanov): $W^Q(t)=W^P(t)+\nu t$, con $\nu=\frac{\mu-r}{\sigma}$ (*market price of risk*). Quindi $W^P(T)=W^Q(T)-\nu T$.
> - Media dell'esponenziale di una normale: $\mathbb{E}[e^{N(a,b^2)}]=e^{a+\frac{b^2}{2}}$. Caso particolare: $\mathbb{E}^Q[S(T)^n]=S_0^n\,e^{nrT+\frac12n(n-1)\sigma^2T}$.
> - Itô per $Y=S^n$: $dY=Y\big[(n m+\tfrac12n(n-1)\sigma^2)dt+n\sigma\,dW\big]$, con $m=\mu$ sotto $P$ e $m=r$ sotto $Q$.

### Tutorial — Exercise 1

**Text.** $S(0)=1$, $r=5\%$, $\mu=8\%$, $\sigma=16\%$, $T=4$.

**1.** Determine the *historical probability* $P$ that a European *call* on $S$ with strike $K=1$ closes *in the money* at maturity $T$.

> **Soluzione passo per passo.**
> 1. "In the money" per una call vuol dire $S(T)>K$.
> 2. Probabilità **storica** ⇒ si usa il drift $\mu$: $S(T)=S_0e^{(\mu-\frac{\sigma^2}{2})T+\sigma\sqrt T Z}$, con $Z\sim N(0,1)$.
> 3. Si passa ai logaritmi: $(\mu-\frac{\sigma^2}{2})T+\sigma\sqrt TZ>\ln\frac{K}{S_0}=0$ ⇔ $Z>-\frac{(\mu-\frac{\sigma^2}{2})\sqrt T}{\sigma}$.
> 4. $P[Z>-a]=N(a)$, quindi $P[S(T)>1]=N\Big(\frac{(0.08-0.0128)\cdot2}{0.16}\Big)=\mathbf{N(0.84)}\approx0.80$.

**2.** Find the strike $K'$ such that the *risk-neutral probability* $Q$ that a European call with strike $K'$ closes in the money at $T$ equals the probability of the previous point.

> **Soluzione passo per passo.**
> 1. Sotto $Q$ la probabilità è $Q[S(T)>K']=N(d_2)$ con $d_2=\frac{\ln\frac{S_0}{K'}+(r-\frac{\sigma^2}{2})T}{\sigma\sqrt T}$.
> 2. Imponiamo che sia uguale a $N(0.84)$: siccome $N$ è crescente basta uguagliare gli argomenti: $\ln\frac{1}{K'}+(r-\frac{\sigma^2}2)T=0.84\cdot\sigma\sqrt T=(\mu-\frac{\sigma^2}{2})T$.
> 3. I termini $-\frac{\sigma^2}{2}T$ si cancellano: $\ln\frac1{K'}=(\mu-r)T=0.12$ ⇒ $K'=e^{-0.12}\approx\mathbf{0.8869}$.
> 4. **Intuizione:** sotto $Q$ il titolo cresce meno (drift $r<\mu$), quindi per avere la stessa probabilità di finire sopra lo strike bisogna abbassare lo strike.

**3.** Let $W^Q$ be the standard BM under $Q$. Compute, for $t\in(0,T)$: $\mathbb{E}^Q[(W^Q(T)-W^Q(t))^2|\mathcal{F}_t]$, $\mathbb{E}^Q[(W^Q(t))^2|\mathcal{F}_t]$, $\mathbb{E}^Q[(W^Q(T)-W^Q(t))W^Q(t)|\mathcal{F}_t]$ and $\mathbb{E}^Q[(W^Q(T))^2|\mathcal{F}_t]$.

> **Soluzione passo per passo.** Regola generale: in $t$ il valore $W^Q(t)$ è **noto** (si tratta come una costante), mentre l'incremento $W^Q(T)-W^Q(t)$ è **indipendente** da $\mathcal{F}_t$ ed è $N(0,T-t)$.
> 1. $\mathbb{E}^Q_t[(W^Q(T)-W^Q(t))^2]$: l'incremento è indipendente, quindi la media condizionata è quella non condizionata, cioè la varianza: $\mathbf{T-t}$.
> 2. $\mathbb{E}^Q_t[(W^Q(t))^2]=\mathbf{(W^Q(t))^2}$ (è già noto in $t$).
> 3. $\mathbb{E}^Q_t[(W^Q(T)-W^Q(t))W^Q(t)]=W^Q(t)\cdot\mathbb{E}^Q[W^Q(T)-W^Q(t)]=W^Q(t)\cdot0=\mathbf{0}$ ("tiro fuori ciò che è noto").
> 4. $W^Q(T)=W^Q(t)+(W^Q(T)-W^Q(t))$, quindi $(W^Q(T))^2=(W^Q(t))^2+2W^Q(t)(W^Q(T)-W^Q(t))+(W^Q(T)-W^Q(t))^2$. Sommando i tre risultati: $\mathbb{E}^Q_t[(W^Q(T))^2]=\mathbf{(W^Q(t))^2+T-t}$.

**4.** Consider the European derivative with payoff $Y=(W(T))^2$, where $W$ is the standard BM under the *historical* probability $P$. Determine its NA price for any $t\in[0,T]$.

> **Soluzione passo per passo.**
> 1. Il prezzo si calcola sotto $Q$, ma il payoff è scritto con il Brownian motion **storico** $W=W^P$. Bisogna prima riscriverlo con $W^Q$: per Girsanov $W^P(T)=W^Q(T)-\nu T$ con $\nu=\frac{\mu-r}{\sigma}=\frac{0.03}{0.16}=0.1875$, quindi $\nu T=0.75$.
> 2. $S_Y(t)=e^{-r(T-t)}\mathbb{E}^Q_t[(W^Q(T)-\nu T)^2]$. Pongo $c=W^Q(t)-\nu T$ (noto in $t$): $W^Q(T)-\nu T=c+(W^Q(T)-W^Q(t))$, quindi la media del quadrato è $c^2+(T-t)$ (come al punto 3).
> 3. $S_Y(t)=e^{-r(T-t)}\big[(W^Q(t)-\nu T)^2+T-t\big]$. Siccome $W^Q(t)=W(t)+\nu t$, equivalentemente $S_Y(t)=e^{-r(T-t)}\big[(W(t)-\nu(T-t))^2+T-t\big]$.
> 4. In $t=0$: $S_Y(0)=e^{-0.2}(0.75^2+4)=\mathbf{3.7355}$.
> 5. **Attenzione:** l'errore tipico è calcolare $\mathbb{E}^Q[W(T)^2]=T$ dimenticando che $W$ sotto $Q$ **non** ha media zero (ha media $-\nu T$).

**5.** Consider the derivative with payoff $X=(W(T)-E)^2$, $W$ historical BM, where $E$ is fixed so that $S_X(0)=5E$. Find $E$ such that $S_X(0)<10$.

> **Soluzione passo per passo.**
> 1. Come prima: $W(T)-E=W^Q(T)-(\nu T+E)$, con $W^Q(T)\sim N(0,T)$ sotto $Q$. Media del quadrato = varianza + media$^2$: $\mathbb{E}^Q[(W(T)-E)^2]=T+(\nu T+E)^2$.
> 2. $S_X(0)=e^{-rT}\big[4+(0.75+E)^2\big]=e^{-0.2}(E^2+1.5E+4.5625)$.
> 3. Imponiamo $S_X(0)=5E$: $E^2+1.5E+4.5625=5e^{0.2}E=6.107E$ ⇒ $E^2-4.607E+4.5625=0$ ⇒ $E=1.4412$ oppure $E=3.1658$.
> 4. Si sceglie quella con $S_X(0)=5E<10$, cioè $E<2$: **$E=1.4412$** (prezzo $7.206$). L'altra dà $15.83>10$.

### Tutorial — Exercise 2

**Text.** $S(0)=1$, $r=2\%$, $\mu=7\%$, $\sigma=10\%$.

**1.** Determine the historical probability $P$ that a European *put* with strike $K=0.5$ closes *out of the money* at $T=1$.

> **Soluzione passo per passo.**
> 1. Una put è "out of the money" se $S(T)>K$.
> 2. Probabilità storica: $P[S(1)>0.5]=N\Big(\frac{\ln\frac{S_0}{K}+(\mu-\frac{\sigma^2}{2})T}{\sigma\sqrt T}\Big)=N\Big(\frac{\ln2+0.065}{0.1}\Big)=\mathbf{N(7.58)}\approx1$.
> 3. Ha senso: lo strike è la metà del prezzo attuale e la volatilità è bassa, quindi è quasi impossibile che il prezzo dimezzi in un anno.

**2.** Given $\alpha>0$, apply Itô's formula to compute the stochastic differential of $Y(t)=e^{-\frac12\sigma^2\alpha^2t}(S(t))^\alpha$ under $Q$.

> **Soluzione passo per passo.**
> 1. Sotto $Q$: $dS=rS\,dt+\sigma S\,dW^Q$. Funzione $f(t,x)=e^{-\frac12\sigma^2\alpha^2t}x^\alpha$.
> 2. Derivate: $f_t=-\frac12\sigma^2\alpha^2f$; $f_x=\alpha\frac{f}{x}$; $f_{xx}=\alpha(\alpha-1)\frac{f}{x^2}$.
> 3. Itô: $dY=\big[f_t+f_x\,rS+\frac12f_{xx}\sigma^2S^2\big]dt+f_x\sigma S\,dW^Q=Y\big[-\frac12\sigma^2\alpha^2+\alpha r+\frac12\alpha(\alpha-1)\sigma^2\big]dt+\alpha\sigma Y\,dW^Q$.
> 4. Semplificando ($-\frac12\sigma^2\alpha^2+\frac12\sigma^2\alpha^2-\frac12\alpha\sigma^2$):
> $$\mathbf{dY=\alpha\big(r-\tfrac{\sigma^2}{2}\big)Y\,dt+\alpha\sigma Y\,dW^Q}.$$
> Il fattore $e^{-\frac12\sigma^2\alpha^2t}$ serve proprio a cancellare il termine $\alpha^2$ che nasce da Itô.

**3.** The derivative with payoff $Y(1)=e^{-\frac12\sigma^2\alpha^2}(S(1))^\alpha$ at $T=1$ has initial price $S_Y(0)=1.5$. Determine $\alpha$.

> **Soluzione passo per passo.**
> 1. Dal punto 2, $Y$ è lognormale con drift $\alpha(r-\frac{\sigma^2}{2})$ sotto $Q$ ⇒ $\mathbb{E}^Q[Y(1)]=Y(0)e^{\alpha(r-\frac{\sigma^2}{2})}$, con $Y(0)=S_0^\alpha=1$.
> 2. Prezzo: $S_Y(0)=e^{-r}\mathbb{E}^Q[Y(1)]=\exp\big(-r+\alpha(r-\frac{\sigma^2}{2})\big)$.
> 3. Imponiamo $=1.5$: $-0.02+0.015\,\alpha=\ln1.5=0.4055$ ⇒ $\alpha=\frac{0.4255}{0.015}=\mathbf{28.36}$.

### Tutorial — Exercise 3

**Text.** $S(0)=1$, $r=3\%$, $\mu=7\%$, $\sigma=14\%$.

**1.** Determine the historical probability that a European *put* with strike $K=1$ closes *in the money* at $T=4$.

> **Soluzione passo per passo.** Put in the money ⇔ $S(T)<K$. Probabilità storica, $K=S_0$ ⇒ $\ln\frac{K}{S_0}=0$: $P[S(4)<1]=P\big[Z<-\frac{(\mu-\frac{\sigma^2}{2})\sqrt T}{\sigma}\big]=N\Big(-\frac{0.0602\cdot2}{0.14}\Big)=\mathbf{N(-0.86)}\approx0.195$.

**2.** Compute the stochastic differential of $Y(t)=(S(t))^{1/3}$ under $Q$ and under $P$. Is $Y$ lognormal under both? If so, compute both drifts.

> **Soluzione passo per passo.**
> 1. $f(x)=x^{1/3}$: $f_x=\frac13x^{-2/3}$, $f_{xx}=-\frac29x^{-5/3}$.
> 2. Sotto $P$: $dY=\frac13S^{-2/3}(\mu S\,dt+\sigma S\,dW^P)-\frac12\cdot\frac29S^{-5/3}\sigma^2S^2dt=Y\big[(\tfrac{\mu}{3}-\tfrac{\sigma^2}{9})dt+\tfrac{\sigma}{3}dW^P\big]$.
> 3. Sotto $Q$: uguale con $r$ al posto di $\mu$: $dY=Y\big[(\tfrac r3-\tfrac{\sigma^2}{9})dt+\tfrac\sigma3dW^Q\big]$.
> 4. **Sì, è lognormale** sotto entrambe (stessa forma "$dY=Y(\text{drift}\,dt+\text{vol}\,dW)$"). Drift storico $\frac{0.07}{3}-\frac{0.0196}{9}=\mathbf{0.021156}$; drift risk-neutral $0.01-0.002178=\mathbf{0.007822}$; volatilità $\frac{\sigma}{3}=0.0467$.

**3.** Compute $S_X(0)$ for the derivative with payoff $X=(S(T))^{1/3}$ at $T=4$.

> **Soluzione passo per passo.** $X=Y(T)$ e $Y$ è lognormale sotto $Q$ con drift $0.007822$: $\mathbb{E}^Q[Y(T)]=Y(0)e^{0.007822\cdot4}$, $Y(0)=1$. Prezzo: $S_X(0)=e^{-rT}\mathbb{E}^Q[X]=e^{-0.12+0.03129}=\mathbf{0.91511}$.

**4.** Compute the buy-and-hold strategy with $B$ and $S$ whose initial cost equals the replication cost and whose terminal value replicates $X$ *on average* under $P$.

> **Soluzione passo per passo.**
> 1. Incognite $\vartheta_0,\vartheta_1$ (fisse). Due condizioni:
>    - costo: $\vartheta_0+\vartheta_1S_0=S_X(0)=0.91511$;
>    - media storica: $\mathbb{E}^P[\vartheta_0e^{rT}+\vartheta_1S(T)]=\mathbb{E}^P[X]$.
> 2. Servono: $e^{rT}=e^{0.12}=1.1275$; $\mathbb{E}^P[S(T)]=e^{\mu T}=e^{0.28}=1.3231$; $\mathbb{E}^P[X]=e^{0.021156\cdot4}=1.0883$ (drift storico di $Y$).
> 3. Sostituendo $\vartheta_0=0.91511-\vartheta_1$ nella seconda: $1.0318+0.1956\,\vartheta_1=1.0883$ ⇒ $\mathbf{\vartheta_1=0.2889}$, $\mathbf{\vartheta_0=0.6262}$.

**5.** Let $(\vartheta_0(t),\vartheta_1(t))$ be the self-financing replicating portfolio of the derivative of Point 3. Compute $\vartheta_1(0)$. Long or short on $S$?

> **Soluzione passo per passo.**
> 1. Prezzo a $t$: $S_X(t)=S(t)^{1/3}e^{(-r+0.007822)(T-t)}$.
> 2. Delta = derivata in $S$: $\vartheta_1(t)=\frac13S(t)^{-2/3}e^{(-r+0.007822)(T-t)}=\frac{S_X(t)}{3S(t)}$.
> 3. In $t=0$: $\vartheta_1(0)=\frac{0.91511}{3}=\mathbf{0.3050}>0$ ⇒ **lungo** su $S$.
> 4. Nota: è diverso dal $\vartheta_1=0.2889$ del punto 4. Il buy-and-hold replica solo "in media", la strategia dinamica replica esattamente.

### Tutorial — Exercise 4

**Text.** $S(0)=1$, $r=2\%$, $\mu=6\%$, $\sigma=16\%$, $T=9$.

**1.** Determine the historical probability that a European put with strike $K=1$ closes *out of the money* at $T$.

> **Soluzione passo per passo.** Out of the money per una put ⇔ $S(T)>K$. Con $K=S_0$: $P[S(9)>1]=N\Big(\frac{(\mu-\frac{\sigma^2}{2})\sqrt T}{\sigma}\Big)=N\Big(\frac{0.0472\cdot3}{0.16}\Big)=\mathbf{N(0.885)}\approx0.81$.

**2.** Find $A$ such that $Q[\ln S(T)+A>0]=0.5$. Compute the historical probability of $\{\ln S(T)+A>0\}$.

> **Soluzione passo per passo.**
> 1. Sotto $Q$: $\ln S(T)\sim N\big(\ln S_0+(r-\frac{\sigma^2}{2})T,\ \sigma^2T\big)=N(0.0648,\ 0.2304)$.
> 2. Una normale supera la sua **media** con probabilità esattamente $0.5$. Quindi $\{\ln S(T)>-A\}$ ha probabilità $0.5$ se $-A=0.0648$ ⇒ $\mathbf{A=-0.0648}$.
> 3. Sotto $P$ la media di $\ln S(T)$ è $(\mu-\frac{\sigma^2}{2})T=0.4248$: $P[\ln S(T)>0.0648]=N\Big(\frac{0.4248-0.0648}{0.16\cdot3}\Big)=\mathbf{N(0.75)}\approx0.773$. È più di $0.5$ perché sotto $P$ il titolo cresce di più.

**3.** The payoff of a European derivative is $X=\ln S(T)$. Compute its NA price at $t=0$ and for any $t\in(0,T)$.

> **Soluzione passo per passo.**
> 1. Payoff lineare in $\ln S(T)$ ⇒ basta la media risk-neutral: $\mathbb{E}^Q_t[\ln S(T)]=\ln S(t)+(r-\frac{\sigma^2}{2})(T-t)$.
> 2. $S_X(t)=e^{-r(T-t)}\big[\ln S(t)+(r-\frac{\sigma^2}{2})(T-t)\big]$.
> 3. In $t=0$: $S_X(0)=e^{-0.18}(0+0.0648)=\mathbf{0.05413}$.

**4.** Compute the hedge ratio $\vartheta_1(t)$; find $\vartheta_1(0)$ and $\vartheta_1(t)$, $t\in(0,T)$. Prove the replicating strategy is long on $S$.

> **Soluzione passo per passo.** $\vartheta_1(t)=\frac{\partial S_X(t)}{\partial S(t)}=\frac{e^{-r(T-t)}}{S(t)}$ (la derivata di $\ln S$ è $1/S$). In $t=0$: $\vartheta_1(0)=e^{-0.18}=\mathbf{0.8353}$. È sempre $>0$ perché esponenziale e prezzo sono positivi ⇒ **sempre lungo**.

### Tutorial — Exercise 5

**Text.** $S(0)=1$, $r=3\%$, $\mu=8\%$, $\sigma=12\%$.

**1.** Determine the historical probability that a European put with strike $K=1.5$ closes in the money at $T=4$.

> **Soluzione passo per passo.** $P[S(4)<1.5]=N\Big(\frac{\ln1.5-(\mu-\frac{\sigma^2}{2})T}{\sigma\sqrt T}\Big)=N\Big(\frac{0.4055-0.2912}{0.24}\Big)=\mathbf{N(0.4761)}\approx0.683$.

**2.** Apply Itô to compute the differential of $Y(t)=\sqrt{(S(t))^3}=S^{3/2}$ under $Q$. Is $Y$ lognormal under $Q$? If so, find its RN drift and volatility.

> **Soluzione passo per passo.**
> 1. $f(x)=x^{3/2}$: $f_x=\frac32x^{1/2}$, $f_{xx}=\frac34x^{-1/2}$.
> 2. $dY=\frac32S^{1/2}(rS\,dt+\sigma S\,dW^Q)+\frac12\cdot\frac34S^{-1/2}\sigma^2S^2dt=Y\big[(\tfrac32r+\tfrac38\sigma^2)dt+\tfrac32\sigma\,dW^Q\big]$.
> 3. **Sì, lognormale**: drift RN $\frac32\cdot0.03+\frac38\cdot0.0144=\mathbf{0.0504}$, volatilità $\frac32\sigma=\mathbf{0.18}$.

**3.** A forward on $Y$ requires the long position to buy $Y$ at $T=4$ at a delivery price $F_Y$ fixed at $t=0$ so that the initial price of the contract is zero. Find $F_Y$.

> **Soluzione passo per passo.** Prezzo nullo ⇔ $\mathbb{E}^Q[Y(T)-F_Y]=0$ ⇔ $F_Y=\mathbb{E}^Q[Y(T)]=Y(0)e^{0.0504\cdot4}=e^{0.2016}=\mathbf{1.2234}$.

**4.** A forward on $S$ with delivery price $F_S$ fixed at $t=0$. Find $F_S$ and show that $\frac{\partial F_S}{\partial r}<\frac{\partial F_Y}{\partial r}$.

> **Soluzione passo per passo.**
> 1. $F_S=\mathbb{E}^Q[S(T)]=S_0e^{rT}=e^{0.12}=\mathbf{1.1275}$.
> 2. Derivate: $\frac{\partial F_S}{\partial r}=Te^{rT}=4.51$; $F_Y=e^{(\frac32r+\frac38\sigma^2)T}$ ⇒ $\frac{\partial F_Y}{\partial r}=\frac32T\,F_Y=6\cdot1.2234=7.34$.
> 3. In generale $\frac32TF_Y>TF_S$ perché $\frac32>1$ e $F_Y>F_S$ (l'esponente di $F_Y$ è più grande: $\frac32r+\frac38\sigma^2>r$). Intuizione: $Y=S^{3/2}$ amplifica gli effetti, quindi è più sensibile al tasso.
### Tutorial — Exercise 6

**Text.** $S(0)=1$, $r=4\%$, $\mu=6\%$, $\sigma=16\%$, $T=1$. Here $\nu=\frac{\mu-r}{\sigma}=0.125$.

**1.** Determine the historical probability that a European put with strike $K=1$ closes *out of the money* at $T$.

> **Soluzione passo per passo.** Out of the money ⇔ $S(T)>1=S_0$: $P=N\big(\frac{(\mu-\frac{\sigma^2}{2})\sqrt T}{\sigma}\big)=N\big(\frac{0.0472}{0.16}\big)=\mathbf{N(0.295)}\approx0.616$.

**2.** Consider the derivative with payoff $X=-W(T)$, where $W$ is the historical BM driving $S$. Compute $S_X(0)$, its sensitivity to $\sigma$, and say whether $S_X(0)$ is monotone in $\sigma$.

> **Soluzione passo per passo.**
> 1. Riscrivo con $W^Q$: $W(T)=W^Q(T)-\nu T$ ⇒ $-W(T)=-W^Q(T)+\nu T$.
> 2. Sotto $Q$, $W^Q(T)$ ha media 0 ⇒ $\mathbb{E}^Q[-W(T)]=\nu T=0.125$.
> 3. $S_X(0)=e^{-rT}\nu T=e^{-0.04}\cdot0.125=\mathbf{0.1201}$.
> 4. Sensibilità: $S_X(0)=e^{-rT}\frac{(\mu-r)T}{\sigma}$ ⇒ $\frac{\partial S_X(0)}{\partial\sigma}=-e^{-rT}\frac{(\mu-r)T}{\sigma^2}<0$ per ogni $\sigma>0$ ⇒ **decrescente**, quindi monotona.
> 5. **Perché non vale 0?** Sotto $P$ il payoff ha media zero, ma il prezzo si calcola sotto $Q$. Lì $W$ ha drift negativo $-\nu$, quindi $-W$ ha media positiva.

**3.** Compute the risk-neutral probability that the final payoff of the derivative is positive at $T$.

> **Soluzione passo per passo.** $Q[-W(T)>0]=Q[W^Q(T)<\nu T]=Q\big[Z<\nu\sqrt T\big]=\mathbf{N(0.125)}\approx0.55$.

**4.** For $t\in(0,T)$, rewrite $\{-W(T)>0\}$ with a normal $\mathcal{F}_t$-measurable r.v. and a normal r.v. independent of $\mathcal{F}_t$ (under $Q$). Use this to compute the $\mathcal{F}_t$-conditional RN probability of the event, in terms of $W^Q(t)$ and of $S(t)$. Does it increase or decrease if $S(t)$ increases?

> **Soluzione passo per passo.**
> 1. Scomposizione: $\{-W(T)>0\}=\{W^Q(T)<\nu T\}=\{\underbrace{W^Q(T)-W^Q(t)}_{\text{indip. da }\mathcal{F}_t,\ N(0,T-t)}<\nu T-\underbrace{W^Q(t)}_{\text{noto in }t}\}$.
> 2. Pongo $x=W^Q(t)$: $Q_t=Q\big[Z\sqrt{T-t}<\nu T-x\big]=N\Big(\frac{\nu T-x}{\sqrt{T-t}}\Big)=N\Big(\frac{0.125-x}{\sqrt{1-t}}\Big)$.
> 3. In funzione di $S(t)$: dalla soluzione di Black–Scholes sotto $Q$, $x=W^Q(t)=\frac1\sigma\big[\ln\frac{S(t)}{S_0}-(r-\frac{\sigma^2}{2})t\big]$.
> 4. Se $S(t)$ sale, sale $x$, scende l'argomento di $N$ ⇒ la probabilità **scende**. Intuitivo: $S$ alto vuol dire $W$ alto, quindi è meno probabile che $W(T)$ finisca negativo.

**5.** Compute $S_X(t)$, the NA price of the derivative of Point 2 at any $t\in(0,T)$, in terms of $S(t)$.

> **Soluzione passo per passo.**
> 1. $S_X(t)=e^{-r(T-t)}\mathbb{E}^Q_t[-W^Q(T)+\nu T]=e^{-r(T-t)}\big(-W^Q(t)+\nu T\big)$, perché $W^Q$ è una martingala sotto $Q$.
> 2. Con $x=W^Q(t)$ scritto in funzione di $S(t)$ come al punto 4: $S_X(t)=e^{-0.04(1-t)}(0.125-x)$, $x=6.25\,(\ln S(t)-0.0272\,t)$.
> 3. (Il testo chiama questo derivato "digital", ma il payoff $-W(T)$ è lineare. La soluzione ufficiale lo tratta così.)

### Tutorial — Exercise 7

**Text.** $S(0)=1$, $r=1\%$, $\mu=6\%$, $\sigma=10\%$, $T=2$. The derivative pays $X(\frac T2)=1000\ln S(\frac T2)$ at $t=\frac T2=1$ and $X(T)=1000\ln S(T)$ at $t=T=2$, nothing otherwise.

**1.** Compute $S_X(0)$. If $\sigma$ increases, does $S_X(0)$ increase or decrease?

> **Soluzione passo per passo.**
> 1. Due flussi ⇒ si prezzano separatamente e si sommano (ognuno scontato dalla **sua** data).
> 2. $\mathbb{E}^Q[\ln S(\tau)]=\ln S_0+(r-\frac{\sigma^2}{2})\tau=0.005\,\tau$.
> 3. $S_X(0)=1000\big[e^{-r}\cdot0.005\cdot1+e^{-2r}\cdot0.005\cdot2\big]=1000\cdot0.005\,(0.99005+1.96040)=\mathbf{14.75}$.
> 4. $\sigma$ compare solo in $(r-\frac{\sigma^2}{2})$ ⇒ se $\sigma$ sale il prezzo **scende**.

**2.** Compute $S_X(t)$ in terms of $S(t)$ for $t\in(\frac T2,T)$ and for $t\in(0,\frac T2)$.

> **Soluzione passo per passo.**
> 1. Per $t\in(1,2)$ il primo flusso è già stato pagato (il prezzo è *ex-dividend*): resta solo il secondo. $S_X(t)=1000\,e^{-r(2-t)}\big[\ln S(t)+(r-\frac{\sigma^2}{2})(2-t)\big]$.
> 2. Per $t\in(0,1)$ restano entrambi: $S_X(t)=1000\Big\{e^{-r(1-t)}\big[\ln S(t)+0.005(1-t)\big]+e^{-r(2-t)}\big[\ln S(t)+0.005(2-t)\big]\Big\}$.

**3.** Find the replicating strategy for $t\in(\frac T2,T)$.

> **Soluzione passo per passo.** Delta: $\vartheta_1(t)=\frac{\partial S_X}{\partial S}=\frac{1000\,e^{-r(2-t)}}{S(t)}>0$. Conto bancario: $\vartheta_0(t)=e^{-rt}\big(S_X(t)-\vartheta_1(t)S(t)\big)=1000\,e^{-2r}\big[\ln S(t)+0.005(2-t)-1\big]$.

**4.** Is it true that $P[(\ln S(\frac T2)>0)\cap(\ln S(T)>0)]=P[\ln S(\frac T2)>0]\cdot P[\ln S(T)>0]$? (Hint: you can answer without computing.)

> **Soluzione passo per passo.** **No.** L'uguaglianza vale solo per eventi indipendenti. $\ln S(T)=\ln S(\frac T2)+\ln\frac{S(T)}{S(T/2)}$ **contiene** $\ln S(\frac T2)$: i due eventi dipendono dallo stesso pezzo di Brownian motion $W(1)$, quindi non sono indipendenti. Anzi sono correlati positivamente: se $S(1)$ è sopra 1 è più facile che lo sia anche $S(2)$, quindi la probabilità congiunta è **maggiore** del prodotto. Sarebbero indipendenti $\ln S(\frac T2)$ e l'**incremento** $\ln\frac{S(T)}{S(T/2)}$.

### Tutorial — Exercise 8

**Text.** $S(0)=1$, $r=2\%$, $\mu=4\%$, $\sigma=10\%$, $T=4$.

**1.** Historical probability that a European call with strike $K=2$ closes *out of the money* at $T$.

> **Soluzione passo per passo.** Out of the money per la call ⇔ $S(T)<2$: $P=N\Big(\frac{\ln2-(\mu-\frac{\sigma^2}{2})T}{\sigma\sqrt T}\Big)=N\Big(\frac{0.6931-0.14}{0.2}\Big)=\mathbf{N(2.7657)}\approx0.997$.

**2.** Digital option paying $1$ if $S(T)>S(0)$, $0$ otherwise. Compute $S_X(0)$. If $\sigma$ increases, does $S_X(0)$ increase or decrease?

> **Soluzione passo per passo.**
> 1. Digitale = sconto × probabilità risk-neutral: $S_X(0)=e^{-rT}Q[S(T)>S_0]=e^{-rT}N(d_2)$, $d_2=\frac{(r-\frac{\sigma^2}{2})\sqrt T}{\sigma}=\frac{0.015\cdot2}{0.1}=0.3$.
> 2. $S_X(0)=e^{-0.08}N(0.3)=\mathbf{0.9231\,N(0.3)}\approx0.570$.
> 3. $d_2=\frac{r\sqrt T}{\sigma}-\frac{\sigma\sqrt T}{2}$: entrambi i pezzi scendono se $\sigma$ sale ⇒ il prezzo **scende**.

**3.** For $t\in(0,T)$ rewrite $\big\{\frac{S(T)}{S(t)}>\frac{S(0)}{S(t)}\big\}$ with a normal $\mathcal{F}_t$-measurable r.v. and a normal r.v. independent of $\mathcal{F}_t$ under $Q$; compute the conditional RN probability in terms of $W^Q(t)$.

> **Soluzione passo per passo.**
> 1. A sinistra: $\ln\frac{S(T)}{S(t)}=(r-\frac{\sigma^2}{2})(T-t)+\sigma(W^Q(T)-W^Q(t))$ → **indipendente** da $\mathcal{F}_t$.
> 2. A destra: $\ln\frac{S(0)}{S(t)}=-(r-\frac{\sigma^2}{2})t-\sigma W^Q(t)$ → **noto** in $t$.
> 3. L'evento diventa $\sigma(W^Q(T)-W^Q(t))>-(r-\frac{\sigma^2}{2})T-\sigma W^Q(t)$ ⇒
> $$Q_t=N\Big(\frac{(r-\frac{\sigma^2}{2})T+\sigma W^Q(t)}{\sigma\sqrt{T-t}}\Big).$$

**4.** Compute $S_X(t)$ for any $t\in(0,T)$ in terms of $S(t)$.

> **Soluzione passo per passo.** $S_X(t)=e^{-r(T-t)}Q_t[S(T)>S_0]=e^{-r(T-t)}N\Big(\frac{\ln\frac{S(t)}{S_0}+(r-\frac{\sigma^2}{2})(T-t)}{\sigma\sqrt{T-t}}\Big)$. È la formula del punto 3 riscritta, usando $\sigma W^Q(t)=\ln\frac{S(t)}{S_0}-(r-\frac{\sigma^2}{2})t$.

### Tutorial — Exercise 9

**Text.** $S(0)=100$, $r=1\%$, $\mu=3\%$, $\sigma=10\%$, $T=1$.

**1.** Risk-neutral probability that a European call with strike $K=120$ closes in the money at $T$.

> **Soluzione passo per passo.** $Q[S(1)>120]=N(d_2)=N\Big(\frac{\ln\frac{100}{120}+(0.01-0.005)}{0.1}\Big)=\mathbf{N(-1.7732)}\approx0.038$.

**2.** Consider the historical probability that a put with maturity $T_p$ and strike $K=120$ closes in the money. Is it increasing or decreasing in $T_p$? Find $T_p$ such that it equals $0.5$.

> **Soluzione passo per passo.**
> 1. $P[S(T_p)<120]=N\Big(\frac{\ln1.2-(\mu-\frac{\sigma^2}{2})T_p}{\sigma\sqrt{T_p}}\Big)=N\Big(\frac{0.1823}{0.1\sqrt{T_p}}-\frac{0.025\sqrt{T_p}}{0.1}\Big)$.
> 2. Entrambi i pezzi dell'argomento scendono se $T_p$ cresce ⇒ probabilità **decrescente** in $T_p$ (col tempo il titolo tende a crescere e a superare 120).
> 3. $=0.5$ ⇔ argomento $=0$ ⇔ $\ln1.2=0.025\,T_p$ ⇒ $T_p=\mathbf{7.29}$ anni (la mediana di $S(T_p)$ raggiunge 120).

**3.** $Y(T)=\ln\frac{S(T)}{S(T/2)}$. Compute the RN probability that $Y(T)>0$.

> **Soluzione passo per passo.** $Y\sim N\big((r-\frac{\sigma^2}{2})\frac T2,\ \sigma^2\frac T2\big)=N(0.0025,\ 0.005)$ sotto $Q$ ⇒ $Q[Y>0]=N\Big(\frac{0.0025}{\sqrt{0.005}}\Big)=\mathbf{N(0.03536)}\approx0.514$.

**4.** $X(T)=\ln\frac{S(T)}{S(T/2)}$ if $\ln\frac{S(T/2)}{S(0)}>0$, $0$ otherwise. Is $\ln\frac{S(T)}{S(T/2)}$ independent of $\ln\frac{S(T/2)}{S(0)}$ under $Q$? Compute $Q[X(T)>0]$; is it larger or smaller than $Q[Y(T)>0]$? Compute $S_X(0)$ and $S_X(\frac T2)$.

> **Soluzione passo per passo.**
> 1. **Indipendenti: sì**, dipendono da incrementi di $W^Q$ su intervalli disgiunti ($[0,\frac12]$ e $[\frac12,1]$).
> 2. $X>0$ ⇔ entrambi positivi ⇒ $Q[X>0]=Q[A>0]\,Q[Y>0]=N(0.03536)^2\approx0.264$: **più piccola** di $Q[Y>0]$ (serve una condizione in più).
> 3. $S_X(0)=e^{-r}\mathbb{E}^Q[Y\cdot\mathbf 1_{\{A>0\}}]=e^{-r}\mathbb{E}^Q[Y]\,Q[A>0]$ (indipendenza) $=e^{-0.01}\cdot0.0025\cdot N(0.03536)$.
> 4. In $t=\frac T2$ si sa già se $A>0$: $S_X(\frac T2)=e^{-r/2}\cdot0.0025=0.0024875$ se $\ln\frac{S(T/2)}{S(0)}>0$, e $0$ altrimenti.

**5.** Compute the RN probability that $X(T)>Y(T)$.

> **Soluzione passo per passo.** Se $A>0$ allora $X=Y$ (non "maggiore"). Se $A\le0$ allora $X=0$, che è $>Y$ solo se $Y<0$. Quindi $Q[X>Y]=Q[A<0]\,Q[Y<0]=\big(1-N(0.03536)\big)^2=\mathbf{N(-0.03536)^2}\approx0.236$.

### Tutorial — Exercise 10

**Text.** $S(0)=20$, $r=2\%$, $\mu=6\%$, $\sigma=10\%$, $T=3$. Here $\nu=\frac{\mu-r}{\sigma}=0.4$.

**1.** Determine $\tau>0$ such that $\mathbb{E}^P\big[\frac{S(\tau)}{S(0)}\big]=1.0942$.

> **Soluzione passo per passo.** $\mathbb{E}^P[S(\tau)]=S_0e^{\mu\tau}$ (Lemma 159) ⇒ $e^{0.06\tau}=1.0942$ ⇒ $\tau=\frac{\ln1.0942}{0.06}=\mathbf{1.5}$.

**2.** Determine the strike $K$ of a call such that the historical probability it closes in the money at $T$ equals $0.5$.

> **Soluzione passo per passo.** Probabilità $0.5$ ⇔ $K$ è la **mediana** di $S(T)$ sotto $P$: $K=S_0e^{(\mu-\frac{\sigma^2}{2})T}=20e^{0.055\cdot3}=\mathbf{23.59}$.

**3.** With this $K$: if $\sigma$ increases, is the historical probability of the call ending in the money higher or lower than $0.5$?

> **Soluzione passo per passo.** $P[S(T)>K]=N\Big(\frac{\ln\frac{S_0}{K}+(\mu-\frac{\sigma^2}{2})T}{\sigma\sqrt T}\Big)$. Con $\sigma=10\%$ il numeratore vale 0. Se $\sigma$ sale, $(\mu-\frac{\sigma^2}{2})T$ diminuisce mentre $K$ resta fisso ⇒ numeratore negativo ⇒ probabilità **minore di 0.5**.

**4.** Write $(W(T))^2$ in terms of the risk-neutral BM.

> **Soluzione passo per passo.** $W(T)=W^Q(T)-\nu T=W^Q(T)-1.2$ ⇒ $(W(T))^2=(W^Q(T)-1.2)^2$.

**5.** A derivative on the historical BM pays $X(T)=(W(T))^2-E$, with $E$ such that its initial price is $0$. Find $E$.

> **Soluzione passo per passo.** Prezzo nullo ⇔ $E=\mathbb{E}^Q[(W(T))^2]=\mathbb{E}^Q[(W^Q(T)-\nu T)^2]=\operatorname{Var}+\text{media}^2=T+\nu^2T^2=3+1.44=\mathbf{4.44}$.

**6.** Historical probability that a long position on this derivative has a positive payoff.

> **Soluzione passo per passo.** Sotto $P$, $W(T)\sim N(0,T)$: $P[W(T)^2>4.44]=P[|W(T)|>2.107]=2P\big[Z<-\frac{2.107}{\sqrt3}\big]=\mathbf{2N(-1.2166)}\approx0.224$.

**7.** Compute $\mathbb{E}^Q_t[(W^Q(T))^2]$ for any $t\in(0,T)$.

> **Soluzione passo per passo.** Come nell'Esercizio 1.3: $(W^Q(t))^2+T-t$.

**8.** Compute the NA price of the derivative of Point 5 at any $t\in(0,T)$ in terms of $W^Q(t)$.

> **Soluzione passo per passo.** $\mathbb{E}^Q_t[(W^Q(T)-1.2)^2]=(W^Q(t)-1.2)^2+T-t$ ⇒ $S_X(t)=e^{-r(T-t)}\big[(W^Q(t)-1.2)^2+(3-t)-4.44\big]$. Controllo: in $t=0$ dà $e^{-0.06}(1.44+3-4.44)=0$ ✓.
### Tutorial — Exercise 11

**Text.** $S(0)=1$, $r=1\%$, $\mu=6\%$, $\sigma=15\%$, $T=6$.

**1.** A European derivative has payoff $X(T)=(S(T))^3$ and trades at price $S_X(t)=e^{\alpha(T-t)}S^3(t)$ for $t\in[0,T]$, with $\alpha$ constant. Imposing the BS PDE on $S_X(t)$, find $\alpha$ such that no-arbitrage is preserved.

> **Soluzione passo per passo.**
> 1. Funzione prezzo $F(t,x)=e^{\alpha(T-t)}x^3$. Derivate: $F_t=-\alpha F$; $F_x=3e^{\alpha(T-t)}x^2=\frac{3F}{x}$; $F_{xx}=6e^{\alpha(T-t)}x=\frac{6F}{x^2}$.
> 2. PDE: $F_t+rxF_x+\frac12\sigma^2x^2F_{xx}=rF$ ⇒ $-\alpha F+3rF+3\sigma^2F=rF$.
> 3. Si divide per $F$: $\alpha=2r+3\sigma^2=0.02+0.0675=\mathbf{0.0875}$.
> 4. Verifica con la formula delle potenze: $e^{-r\tau}\mathbb{E}^Q[S^3]=S^3e^{(3r+3\sigma^2-r)\tau}=S^3e^{(2r+3\sigma^2)\tau}$ ✓. Anche la condizione finale torna: $F(T,x)=x^3$.

**2.** Compute the replicating strategy $(\vartheta_0(t),\vartheta_1(t))$ for $t\in[0,T]$. Long or short on $B$ and $S$?

> **Soluzione passo per passo.** $\vartheta_1(t)=F_x=3e^{\alpha(T-t)}S(t)^2>0$ (**lungo $S$**); $\vartheta_0(t)=e^{-rt}(F-\vartheta_1S)=e^{-rt}(1-3)e^{\alpha(T-t)}S^3=-2e^{-rt}e^{\alpha(T-t)}S(t)^3<0$ (**corto $B$**: ci si indebita per comprare più azioni di quante il prezzo ne paghi).

**3.** Compute the historical probability that $S_X(\frac T2)>(S(T))^3$.

> **Soluzione passo per passo.**
> 1. $e^{\alpha\cdot3}S(3)^3>S(6)^3$ ⇔ (radice cubica) $e^{\alpha}S(3)>S(6)$ ⇔ $\ln\frac{S(6)}{S(3)}<\alpha$.
> 2. Sotto $P$: $\ln\frac{S(6)}{S(3)}\sim N\big((\mu-\frac{\sigma^2}{2})\cdot3,\ \sigma^2\cdot3\big)=N(0.14625,\ 0.0675)$.
> 3. $P=N\Big(\frac{0.0875-0.14625}{\sqrt{0.0675}}\Big)=\mathbf{N(-0.2261)}\approx0.41$.

### Tutorial — Exercise 12

**Text.** $S(0)=15$, $r=3\%$, $\mu=7\%$, $\sigma=15\%$, $T=4$.

**1.** A *capitalized digital option* pays $X(T)=B(T)$ if $S(T)>K$, $0$ otherwise, with $K=10$. Determine $S_X(0)$. Is it larger or smaller than $0.5$?

> **Soluzione passo per passo.**
> 1. $S_X(0)=e^{-rT}\mathbb{E}^Q[B(T)\mathbf 1_{\{S(T)>K\}}]=e^{-rT}e^{rT}Q[S(T)>K]=Q[S(T)>K]=N(d_2)$: lo sconto e la capitalizzazione si cancellano.
> 2. $d_2=\frac{\ln1.5+(0.03-0.01125)4}{0.15\cdot2}=\frac{0.4055+0.075}{0.3}=1.6016$ ⇒ $S_X(0)=\mathbf{N(1.6016)}\approx0.945>0.5$.

**2.** Determine $S_X(t)$ for any $t\in(0,T)$.

> **Soluzione passo per passo.** $S_X(t)=e^{-r(T-t)}e^{rT}Q_t[S(T)>K]=e^{rt}N(d_2(t))=B(t)\,N\Big(\frac{\ln\frac{S(t)}{10}+(r-\frac{\sigma^2}{2})(T-t)}{\sigma\sqrt{T-t}}\Big)$.

**3.** Compute $\frac{\partial S_X(0)}{\partial\sigma}$. Is $S_X(0)$ increasing or decreasing in $\sigma$?

> **Soluzione passo per passo.**
> 1. $\frac{\partial}{\partial\sigma}N(d_2)=\phi(d_2)\frac{\partial d_2}{\partial\sigma}$, con $\phi$ la densità normale ($>0$).
> 2. $d_2=\frac{\ln\frac{S_0}{K}+rT}{\sigma\sqrt T}-\frac{\sigma\sqrt T}{2}$ ⇒ $\frac{\partial d_2}{\partial\sigma}=-\frac{\ln\frac{S_0}K+rT}{\sigma^2\sqrt T}-\frac{\sqrt T}{2}<0$, perché $\ln1.5+0.12>0$.
> 3. Quindi $S_X(0)$ è **decrescente** in $\sigma$. Intuizione: l'opzione è già molto "in the money" ($S_0=15>K=10$); più volatilità aumenta solo il rischio di scendere sotto 10.

**4.** Determine the replicating strategy at $t=0$. Long or short in $B$ and $S$?

> **Soluzione passo per passo.** $\vartheta_1(0)=\frac{\partial S_X}{\partial S}=\frac{\phi(d_2)}{S_0\sigma\sqrt T}=\frac{0.1106}{15\cdot0.3}=\mathbf{0.0246}>0$ (**lungo $S$**); $\vartheta_0(0)=S_X(0)-\vartheta_1(0)S_0=0.9454-0.3688=\mathbf{0.5765}>0$ (**lungo $B$**).

### Tutorial — Exercise 13

**Text.** $S(0)=1$, $r=5\%$, $\mu=8\%$, $\sigma=20\%$, $T=9$.

**1.** A forward contract on $S$ has payoff $S(T)-F$; $F$ is set at $t=0$ so that the initial price is zero. Find $F$.

> **Soluzione passo per passo.** $F=\mathbb{E}^Q[S(T)]=S_0e^{rT}=e^{0.45}=\mathbf{1.5683}$.

**2.** Historical probability that the forward has a positive payoff at $T$. Is it increasing or decreasing in $\sigma$?

> **Soluzione passo per passo.** $P[S(T)>S_0e^{rT}]=N\Big(\frac{(\mu-r-\frac{\sigma^2}{2})T}{\sigma\sqrt T}\Big)=N\Big(\frac{(0.08-0.05-0.02)\cdot9}{0.6}\Big)=\mathbf{N(0.15)}\approx0.56$. L'argomento è $\frac{(\mu-r)\sqrt T}{\sigma}-\frac{\sigma\sqrt T}{2}$: scende se $\sigma$ sale ⇒ **decrescente**.

**3.** Let $\alpha>0$. Compute $\mathbb{E}^Q[S(T)^\alpha]$.

> **Soluzione passo per passo.** $S(T)^\alpha=S_0^\alpha e^{\alpha(r-\frac{\sigma^2}{2})T+\alpha\sigma W^Q(T)}$, con $\alpha\sigma W^Q(T)\sim N(0,\alpha^2\sigma^2T)$ ⇒ $\mathbb{E}^Q[S(T)^\alpha]=S_0^\alpha\exp\big(\alpha(r-\frac{\sigma^2}{2})T+\frac12\alpha^2\sigma^2T\big)$.

**4.** The derivative pays $X(T)=S(T)^\alpha$. Find $\alpha>0$ such that $S_X(0)=e^{0.81}$. (Use this $\alpha$ from now on.)

> **Soluzione passo per passo.** $S_X(0)=e^{-rT}\mathbb{E}^Q[S^\alpha]$ ⇒ esponente $-0.45+0.27\alpha+0.18\alpha^2=0.81$ ⇒ $\alpha^2+1.5\alpha-7=0$ ⇒ $\alpha=\frac{-1.5+5.5}{2}=\mathbf{2}$ (l'altra radice, $-3.5$, è negativa).

**5.** Find the price of the derivative for all $t\in[0,T]$.

> **Soluzione passo per passo.** Con $\alpha=2$: $S_X(t)=e^{-r(T-t)}S(t)^2e^{(2r+\sigma^2)(T-t)}=S(t)^2e^{(r+\sigma^2)(T-t)}=S(t)^2e^{0.09(9-t)}$.

**6.** Find the replicating strategy $\vartheta^R$ for all $t$. Long or short on $B$ and $S$?

> **Soluzione passo per passo.** $\vartheta^R_1(t)=2S(t)e^{0.09(9-t)}>0$ (**lungo $S$**); $\vartheta^R_0(t)=e^{-rt}(S_X-\vartheta_1S)=-S(t)^2e^{0.09(9-t)}e^{-rt}<0$ (**corto $B$**). In $t=0$: $\vartheta_1^R(0)=2e^{0.81}=4.4958$, $\vartheta_0^R(0)=-e^{0.81}=-2.2479$.

**7.** Compute the historical probability that the terminal value of the buy-and-hold portfolio $\vartheta^{BH}(t)=\vartheta^R(0)$ exceeds $X(T)$: $P[V_{\vartheta^{BH}}(T)>X(T)]$.

> **Soluzione passo per passo.**
> 1. $V^{BH}(T)=\vartheta_0^R(0)e^{rT}+\vartheta_1^R(0)S(T)=-e^{1.26}+2e^{0.81}S(T)$.
> 2. Con $y=S(T)$: $-e^{1.26}+2e^{0.81}y>y^2$ ⇔ $y^2-2e^{0.81}y+e^{1.26}<0$ ⇔ $y$ tra le radici $y_1=1.0119$ e $y_2=3.4839$.
> 3. Sotto $P$: $\ln S(9)\sim N(0.54,\ 0.36)$ ⇒ $P=N\Big(\frac{\ln3.4839-0.54}{0.6}\Big)-N\Big(\frac{\ln1.0119-0.54}{0.6}\Big)=\mathbf{N(1.1803)-N(-0.8803)}\approx0.69$.
> 4. Intuizione: il buy-and-hold è una retta in $S(T)$ tangente alla parabola $S(T)^2$ nel punto di partenza. Batte la parabola solo in un intervallo intorno a quel punto e perde quando $S$ si muove molto (in alto o in basso).

**8.** Determine the self-financing strategy $\vartheta^*$ that coincides with $\vartheta^{BH}$ on $[0,\frac T2[$ and is rebalanced only at $t=\frac T2$ with $\vartheta^*_1(t)=\vartheta^R_1(\frac T2)$ for $t\in[\frac T2,T]$.

> **Soluzione passo per passo.**
> 1. Fino a $\frac T2=4.5$: $\vartheta^*=\vartheta^R(0)=(-e^{0.81},\ 2e^{0.81})$.
> 2. In $4.5$ si cambia il numero di azioni in $\vartheta_1^*=\vartheta_1^R(4.5)=2S(4.5)e^{0.09\cdot4.5}=2.9986\,S(4.5)$.
> 3. **Autofinanziamento:** il valore del portafoglio vecchio deve pagare quello nuovo, $\vartheta_0(0)B(4.5)+\vartheta_1(0)S(4.5)=\vartheta^*_0B(4.5)+\vartheta^*_1S(4.5)$ ⇒
> $$\vartheta_0^*=\vartheta_0(0)+\big(\vartheta_1(0)-\vartheta_1^*\big)\frac{S(4.5)}{B(4.5)}=-2.2479+3.5900\,S(4.5)-2.3944\,S(4.5)^2,$$
> con $B(4.5)=e^{0.225}$.
> 4. **Nota sulla soluzione ufficiale:** il foglio ufficiale scrive $2.8666\,S$ al posto di $3.5900\,S$, cioè divide per $B(T)=e^{0.45}$ invece che per $B(T/2)=e^{0.225}$.

**9.** Does $\vartheta^*$ super-replicate on average under $P$ the payoff of Point 4, i.e. is $\mathbb{E}^P[V_{\vartheta^*}(T)]>\mathbb{E}^P[X(T)]$?

> **Soluzione passo per passo.**
> 1. $V^*(T)=\vartheta^*_0e^{rT}+\vartheta^*_1S(T)$. Servono, con $S_h=S(4.5)$: $\mathbb{E}^P[S_h]=e^{0.36}=1.4333$; $\mathbb{E}^P[S_h^2]=e^{(2\mu+\sigma^2)4.5}=e^{0.9}=2.4596$; $\mathbb{E}^P[S_hS(T)]=\mathbb{E}^P[S_h^2]e^{\mu\cdot4.5}$ (tower property: $\mathbb{E}^P_{4.5}[S(T)]=S_he^{\mu\cdot4.5}$).
> 2. $\mathbb{E}^P[V^*(T)]=e^{0.45}(-2.2479+3.5900\cdot1.4333-2.3944\cdot2.4596)+2.9986\cdot2.4596\cdot1.4333\approx\mathbf{5.88}$.
> 3. $\mathbb{E}^P[X(T)]=\mathbb{E}^P[S(T)^2]=e^{(2\mu+\sigma^2)T}=e^{1.8}=\mathbf{6.05}$.
> 4. Quindi $5.88<6.05$: **no**, $\vartheta^*$ non super-replica in media. Però va meglio del buy-and-hold puro ($\mathbb{E}^P[V^{BH}(T)]=5.71$): ribilanciare una volta avvicina la strategia alla replica perfetta, che richiederebbe ribilanciamento continuo.
> 5. **Nota sulla soluzione ufficiale:** il foglio ufficiale ottiene $8.83>6.05$ e conclude di sì. Contiene due errori: il coefficiente $2.8666$ del punto 8 e l'uso di $e^{\mu T}$ al posto di $e^{\mu T/2}$ per $\mathbb{E}^P[S(T)|\mathcal{F}_{T/2}]$. Una simulazione Monte Carlo (2 milioni di scenari) conferma $\mathbb{E}^P[V^*(T)]\approx5.89$.

### Tutorial — Exercise 14

**Text.** $S(0)=1$, $r=1\%$, $\mu=4\%$, $\sigma=20\%$, $T=4$.

**1.** Compute the stochastic differential of $Y(t)=e^{2t}(S(t))^3$ under $P$ and under $Q$. Is $Y$ lognormal under $Q$? If so, find its drift and volatility under $Q$.

> **Soluzione passo per passo.**
> 1. $f(t,x)=e^{2t}x^3$: $f_t=2f$, $f_x=\frac{3f}{x}$, $f_{xx}=\frac{6f}{x^2}$.
> 2. Sotto $P$: $dY=\big[2Y+3\mu Y+\frac12\cdot6\sigma^2Y\big]dt+3\sigma Y\,dW^P=Y\big[(2+3\mu+3\sigma^2)dt+3\sigma dW^P\big]$.
> 3. Sotto $Q$: $dY=Y\big[(2+3r+3\sigma^2)dt+3\sigma dW^Q\big]$.
> 4. **Sì, lognormale**: drift RN $2+0.03+0.12=\mathbf{2.15}$, volatilità $3\sigma=\mathbf{0.6}$ (drift storico $2+0.12+0.12=2.24$).

**2.** A European derivative pays $X(T)=Y(T)$ at $T=4$. Compute its NA price at $t=0$.

> **Soluzione passo per passo.** $S_X(0)=e^{-rT}\mathbb{E}^Q[Y(T)]=e^{-0.04}\,Y(0)\,e^{2.15\cdot4}=e^{8.56}\approx\mathbf{5218.7}$.

**3.** If $\sigma$ increases, does the initial price increase or decrease?

> **Soluzione passo per passo.** $S_X(0)=\exp\big((2+2r+3\sigma^2)T\big)$: $\sigma$ entra con segno $+$ ⇒ **aumenta**.

**4.** Compute the replicating strategy at $t=0$. Short/long on $S$ and $B$?

> **Soluzione passo per passo.** Il prezzo è $S_0^3\times$costante ⇒ $\vartheta_1(0)=3S_0^2e^{8.56}=15656$ (**lungo $S$**); $\vartheta_0(0)=S_X(0)-\vartheta_1(0)S_0=-2e^{8.56}=-10437$ (**corto $B$**).

**5.** Compute the NA price for any $t\in(0,T)$ in terms of $S(t)$.

> **Soluzione passo per passo.** $S_X(t)=e^{-r(T-t)}e^{2T}\mathbb{E}^Q_t[S(T)^3]=e^{8}S(t)^3e^{(3r+3\sigma^2)(T-t)}e^{-r(T-t)}=e^{8}S(t)^3e^{0.14(4-t)}$.

**6.** Find the replicating strategy for $t\in(0,T)$.

> **Soluzione passo per passo.** $\vartheta_1(t)=3e^{8}S(t)^2e^{0.14(4-t)}$; $\vartheta_0(t)=e^{-rt}(S_X-\vartheta_1S)=-2e^{8}S(t)^3e^{0.14(4-t)}e^{-0.01t}$. Sempre lungo $S$ e corto $B$.
