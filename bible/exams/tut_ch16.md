*Tutorial "Exercises: Continuous-Time Market" (14 esercizi). Qui sotto ogni punto c'è la **soluzione ufficiale della prof spiegata passo per passo**: stessi passaggi e stesse formule, nello stesso ordine, ognuno accompagnato dal motivo per cui si fa. Come nella soluzione ufficiale, il tasso privo di rischio si chiama $\delta$ (nella teoria lo chiamiamo $r$): $B(t)=e^{\delta t}$.*

> **Kit di base (da tenere a portata di mano).**
> - Sotto $P$: $S(t)=S(0)\,e^{(\mu-\frac{\sigma^2}{2})t+\sigma W^P(t)}$. Sotto $Q$: $S(t)=S(0)\,e^{(\delta-\frac{\sigma^2}{2})t+\sigma W^Q(t)}$. Cambia solo il drift ($\mu\to\delta$), la volatilità resta $\sigma$.
> - $W^P(t)\sim N(0,t)$ sotto $P$, $W^Q(t)\sim N(0,t)$ sotto $Q$. Si scrive $W(t)=\sqrt t\,Z$ con $Z\sim N(0,1)$.
> - Girsanov: $W^Q(t)=W^P(t)+\frac{\mu-\delta}{\sigma}t$, cioè $W^P(t)=W^Q(t)-\frac{\mu-\delta}{\sigma}t$.
> - Probabilità con la normale standard: $P[Z<a]=N(a)$; $P[Z>a]=1-N(a)=N(-a)$ (simmetria).
> - $\mathbb{E}\big[e^{N(a,b^2)}\big]=e^{a+\frac{b^2}{2}}$.
> - Prezzo di non arbitraggio: $S_X(t)=\mathbb{E}^Q\big[e^{-\delta(T-t)}X\,\big|\,\mathcal{F}_t\big]$.
> - Itô per $Y=f(t,S)$: $dY=\big[f_t+f_S\,(\text{drift di }S)+\frac12f_{SS}\,\sigma^2S^2\big]dt+f_S\,\sigma S\,dW$.

### Tutorial — Exercise 1

**Text.** $S(0)=1$, $\delta=5\%$, $\mu=8\%$, $\sigma=16\%$, $T=4$.

**1.** Determine the *historical probability* $P$ that a European *call* option on $S$ with strike price $K=1$ closes *in the money* at the maturity $T$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre la domanda.** Una call finisce *in the money* se $S(T)>K$. Si chiede una probabilità **storica**, quindi si usa la formula di $S(T)$ **sotto $P$** (drift $\mu$). La prof divide subito per $S(0)$:
> $$P[S(T)>K]=P\Big[e^{(\mu-\frac{\sigma^2}{2})T+\sigma W^P(T)}>\frac{K}{S(0)}\Big].$$
>
> **Passo 2 — Logaritmo.** Il logaritmo è crescente, quindi la disuguaglianza non cambia verso:
> $$=P\Big[\big(\mu-\tfrac{\sigma^2}{2}\big)T+\sigma W^P(T)>\ln\tfrac{K}{S(0)}\Big].$$
>
> **Passo 3 — Standardizzare.** $W^P(T)\sim N(0,T)$, quindi $W^P(T)=\sqrt T\,Z$ con $Z\sim N(0,1)$. Si porta a destra il drift e si divide per $\sigma\sqrt T>0$ (il verso resta uguale):
> $$=P\Big[Z>\frac{1}{\sigma\sqrt T}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big].$$
>
> **Passo 4 — Simmetria della normale.** $Z$ e $-Z$ hanno la stessa distribuzione, quindi $P[Z>a]=P[Z<-a]$:
> $$=P\Big[Z<-\frac{1}{\sigma\sqrt T}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=N\Big(-\frac{1}{\sigma\sqrt T}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big).\qquad(*)$$
> Si passa a "$<$" perché la tabella (e la funzione $N$) dà le probabilità del tipo $P[Z<a]=N(a)$.
>
> **Passo 5 — Numeri.** $\ln\frac{K}{S(0)}=\ln1=0$; $\mu-\frac{\sigma^2}2=0.08-\frac{0.0256}{2}=0.0672$; $\sigma\sqrt T=0.16\cdot2=0.32$:
> $$N\Big(-\frac{1}{0.32}\big(0-0.0672\cdot4\big)\Big)=N\Big(\frac{0.2688}{0.32}\Big)=\mathbf{N(0.84)=0.79955}.$$

**2.** Find the strike price $K'$ such that the *risk-neutral probability* $Q$ that a European *call* option on $S$ with strike price $K'$ closes at the maturity $T$ *in the money* is equal to the probability computed at the previous point.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Stessi conti del punto 1, ma sotto $Q$.** Ora la probabilità è **risk-neutral**: si usa $S(T)$ sotto $Q$ (drift $\delta$) e si ripetono gli stessi quattro passaggi (dividere per $S(0)$, logaritmo, standardizzare con $Z'\sim N(0,1)$ sotto $Q$, simmetria):
> $$Q[S(T)>K']=N\Big(-\frac{1}{\sigma\sqrt T}\Big(\ln\frac{K'}{S(0)}-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\Big).\qquad(**)$$
>
> **Passo 2 — Uguagliare le due probabilità.** $N$ è strettamente crescente: $N(a)=N(b)$ se e solo se $a=b$. Quindi basta uguagliare gli **argomenti** di $(*)$ e $(**)$:
> $$-\frac{1}{\sigma\sqrt T}\Big(\ln\frac{K'}{S(0)}-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)=-\frac{1}{\sigma\sqrt T}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big).$$
>
> **Passo 3 — Semplificare.** Si moltiplica per $-\sigma\sqrt T$ e si separa il logaritmo ($\ln\frac{a}{b}=\ln a-\ln b$):
> $$\ln K'-\ln S(0)-\big(\delta-\tfrac{\sigma^2}{2}\big)T=\ln K-\ln S(0)-\big(\mu-\tfrac{\sigma^2}{2}\big)T.$$
> $\ln S(0)$ compare da entrambe le parti e si cancella; lo stesso succede ai due termini $-\frac{\sigma^2}{2}T$. Resta:
> $$\ln K'=\delta T+\ln K-\mu T=(\delta-\mu)T+\ln K.$$
>
> **Passo 4 — Numeri.** $\ln K'=(0.05-0.08)\cdot4+\ln1=-0.12$ ⇒ $K'=e^{-0.12}=\mathbf{0.88692}$.
>
> **Perché è più basso di $K=1$:** sotto $Q$ il titolo cresce meno ($\delta<\mu$); per avere la stessa probabilità di finire sopra lo strike, lo strike deve essere più basso.

**3.** Let $W^Q$ be the standard BM under $Q$. Compute $\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))^2\big|\mathcal{F}_t\big]$, $\mathbb{E}^Q\big[(W^Q(t))^2\big|\mathcal{F}_t\big]$, $\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))\cdot W^Q(t)\big|\mathcal{F}_t\big]$ and $\mathbb{E}^Q\big[(W^Q(T))^2\big|\mathcal{F}_t\big]$ for $t\in(0,T)$.

> **Soluzione ufficiale, passo per passo.** Le due proprietà che si usano sempre:
> - $W^Q(t)$ è **$\mathcal{F}_t$-misurabile**: in $t$ è un numero noto;
> - l'incremento $W^Q(T)-W^Q(t)$ è **indipendente da $\mathcal{F}_t$** (Definizione 141, incrementi indipendenti) ed è $N(0,T-t)$.
>
> **(a)** $\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))^2\big|\mathcal{F}_t\big]=\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))^2\big]$ *perché l'incremento è indipendente da $\mathcal{F}_t$* (Prop. 140: la media condizionata di una variabile indipendente è la media semplice). Poi $=T-t$ *perché l'incremento è $N(0,T-t)$*: per una variabile a media zero, la media del quadrato è la varianza.
>
> **(b)** $\mathbb{E}^Q\big[(W^Q(t))^2\big|\mathcal{F}_t\big]=(W^Q(t))^2$ *perché $W^Q(t)$ è misurabile rispetto a $\mathcal{F}_t$*: ciò che è già noto non va "previsto".
>
> **(c)** Tre passaggi:
> $$\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))W^Q(t)\big|\mathcal{F}_t\big]=W^Q(t)\,\mathbb{E}^Q\big[W^Q(T)-W^Q(t)\big|\mathcal{F}_t\big]$$
> *perché $W^Q(t)$ è noto e si porta fuori* ("taking out what is known", Prop. 82);
> $$=W^Q(t)\,\mathbb{E}^Q\big[W^Q(T)-W^Q(t)\big]$$
> *perché l'incremento è indipendente*;
> $$=W^Q(t)\cdot0=0$$
> *perché l'incremento ha media zero*.
>
> **(d)** Il trucco è scrivere $W^Q(T)$ come "noto + incremento", $W^Q(T)=\big(W^Q(T)-W^Q(t)\big)+W^Q(t)$, e sviluppare il quadrato $(a+b)^2=a^2+b^2+2ab$:
> $$\mathbb{E}^Q\big[(W^Q(T))^2\big|\mathcal{F}_t\big]=\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))^2\big|\mathcal{F}_t\big]+\mathbb{E}^Q\big[(W^Q(t))^2\big|\mathcal{F}_t\big]+2\,\mathbb{E}^Q\big[(W^Q(T)-W^Q(t))W^Q(t)\big|\mathcal{F}_t\big].$$
> Ora si usano i risultati (a), (b), (c):
> $$=T-t+(W^Q(t))^2+2\cdot0=\mathbf{T-t+(W^Q(t))^2}.$$

**4.** Consider the European derivative whose final payoff is $Y=(W(T))^2$, where $W$ is the standard BM under the *historical probability* $P$. Determine its no arbitrage price for any $t\in[0,T]$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Formula del prezzo.** Media sotto $Q$ del payoff, condizionata a $\mathcal{F}_t$ e scontata per il tempo che manca:
> $$S_Y(t)=e^{-\delta(T-t)}\,\mathbb{E}^Q\big[(W(T))^2\big|\mathcal{F}_t\big].$$
>
> **Passo 2 — Girsanov.** Il payoff è scritto con $W$, il BM **storico**, che sotto $Q$ non ha media zero. Si sostituisce $W(T)=W^Q(T)-\frac{\mu-\delta}{\sigma}T$:
> $$=e^{-\delta(T-t)}\,\mathbb{E}^Q\Big[\Big(W^Q(T)-\frac{\mu-\delta}{\sigma}T\Big)^2\Big|\mathcal{F}_t\Big].$$
>
> **Passo 3 — Sviluppare il quadrato** $(a-b)^2=a^2+b^2-2ab$ e spezzare la media (linearità; i numeri escono dalla media):
> $$=e^{-\delta(T-t)}\Big\{\mathbb{E}^Q\big[(W^Q(T))^2\big|\mathcal{F}_t\big]+\mathbb{E}^Q\Big[\Big(\frac{\mu-\delta}{\sigma}T\Big)^2\Big|\mathcal{F}_t\Big]-2\frac{\mu-\delta}{\sigma}T\,\mathbb{E}^Q\big[W^Q(T)\big|\mathcal{F}_t\big]\Big\}.$$
>
> **Passo 4 — Calcolare i tre pezzi.**
> - il primo è il punto 3(d): $T-t+(W^Q(t))^2$;
> - il secondo è un numero (non c'è nulla di aleatorio): $\big(\frac{\mu-\delta}{\sigma}T\big)^2$;
> - nel terzo $\mathbb{E}^Q[W^Q(T)|\mathcal{F}_t]=W^Q(t)$, *perché $W^Q$ è una $Q$-martingala* (Prop. 144).
> $$S_Y(t)=e^{-\delta(T-t)}\Big\{T-t+(W^Q(t))^2+\Big(\frac{\mu-\delta}{\sigma}T\Big)^2-2\frac{\mu-\delta}{\sigma}T\,W^Q(t)\Big\}.$$
>
> **Passo 5 — Numeri.** $\frac{\mu-\delta}{\sigma}=\frac{0.03}{0.16}=0.1875$; per $T=4$: $\frac{\mu-\delta}{\sigma}T=0.75$, al quadrato $0.5625$, raddoppiato $1.5$:
> $$S_Y(t)=e^{-0.05(4-t)}\Big\{4-t+(W^Q(t))^2+0.5625-1.5\,W^Q(t)\Big\}.$$
> In $t=0$ ($W^Q(0)=0$): $S_Y(0)=e^{-0.2}(4.5625)\approx3.7355$.

**5.** Consider the derivative with payoff $X=(W(T)-E)^2$, where $W$ is the standard BM under $P$, and $E$ is fixed so that $S_X(0)$, the initial NA price, equals $5\cdot E$. Find $E$ such that $S_X(0)<10$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo e Girsanov** (come al punto 4):
> $$S_X(0)=e^{-\delta T}\,\mathbb{E}^Q\big[(W(T)-E)^2\big]=e^{-\delta T}\,\mathbb{E}^Q\Big[\Big(W^Q(T)-\frac{\mu-\delta}{\sigma}T-E\Big)^2\Big].$$
>
> **Passo 2 — Sviluppare il quadrato**, con $a=W^Q(T)$ e $b=-\frac{\mu-\delta}{\sigma}T-E$ (un numero): $(a+b)^2=a^2+b^2+2ab$:
> $$=e^{-\delta T}\,\mathbb{E}^Q\Big[(W^Q(T))^2+\Big(-\frac{\mu-\delta}{\sigma}T-E\Big)^2+2W^Q(T)\Big(-\frac{\mu-\delta}{\sigma}T-E\Big)\Big].$$
>
> **Passo 3 — Medie.** $\mathbb{E}^Q[(W^Q(T))^2]=T$ (varianza); il secondo termine è un numero (e $(-x)^2=x^2$); $\mathbb{E}^Q[W^Q(T)]=0$, quindi l'ultimo termine sparisce:
> $$=e^{-\delta T}\Big(T+\Big(\frac{\mu-\delta}{\sigma}T+E\Big)^2+0\Big).$$
>
> **Passo 4 — Numeri** ($\frac{\mu-\delta}{\sigma}T=0.75$) e sviluppo $(0.75+E)^2=E^2+1.5E+0.5625$:
> $$S_X(0)=\exp(-0.05\cdot4)\cdot\big(4+(0.75+E)^2\big)=\exp(-0.2)\cdot\big(E^2+1.5E+4.5625\big).$$
>
> **Passo 5 — Imporre $S_X(0)=5E$.** Si moltiplicano entrambi i lati per $\exp(0.2)=1.2214$:
> $$E^2+1.5E+4.5625=5\cdot1.2214\,E=6.107E\ \Rightarrow\ E^2-4.607E+4.5625=0.$$
>
> **Passo 6 — Risolvere l'equazione di secondo grado:** $E=\frac{4.607\pm\sqrt{4.607^2-4\cdot4.5625}}{2}$ ⇒ $E=1.4412$ oppure $E=3.1658$.
>
> **Passo 7 — Scegliere con il vincolo.** Si calcola il prezzo con entrambe:
> - $E=1.4412$: $S_X(0)=5\cdot1.4412=7.206<10$ ✓;
> - $E=3.1658$: $S_X(0)=5\cdot3.1658=15.829>10$ ✗.
>
> Soluzione: **$E=1.4412$**.

### Tutorial — Exercise 2

**Text.** $S(0)=1$, $\delta=2\%$, $\mu=7\%$, $\sigma=10\%$.

**1.** Determine the *historical probability* $P$ that a European *put* option on $S$ with strike price $K=0.5$ closes *out of the money* at the maturity $T=1$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre la domanda.** Una put è *out of the money* quando non paga nulla, cioè quando $S(T)\ge K$. Probabilità storica ⇒ drift $\mu$, con $T=1$:
> $$P[S(1)\ge K]=P\Big[e^{(\mu-\frac{\sigma^2}{2})\cdot1+\sigma W^P(1)}\ge\frac{K}{S(0)}\Big].$$
>
> **Passo 2 — Logaritmo:** $P\Big[\big(\mu-\frac{\sigma^2}{2}\big)\cdot1+\sigma W^P(1)\ge\ln\frac{K}{S(0)}\Big]$.
>
> **Passo 3 — Standardizzare** ($W^P(1)=\sqrt1\,Z$):
> $$=P\Big[Z\ge\frac{1}{\sigma\sqrt1}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)\cdot1\Big)\Big].$$
>
> **Passo 4 — Simmetria:** $P[Z\ge a]=N(-a)$:
> $$=N\Big(-\frac{1}{\sigma\sqrt1}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)\cdot1\Big)\Big).$$
>
> **Passo 5 — Numeri:** $\ln\frac{0.5}{1}=-0.6931$; $\mu-\frac{\sigma^2}{2}=0.07-0.005=0.065$:
> $$N\Big(-\frac{1}{0.10}\big(-0.6931-0.065\big)\Big)=\mathbf{N(7.5815)\approx1}.$$
> È praticamente certo: per finire sotto 0.5 il titolo dovrebbe dimezzare in un anno con volatilità del 10%.

**2.** Given $\alpha>0$, apply Itô's formula to compute the stochastic differential of $Y(t)=e^{-\frac12\sigma^2\alpha^2t}\cdot(S(t))^\alpha$ with respect to the *risk-neutral probability* $Q$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scegliere la funzione.** $Y(t)=f(t,S(t))$ con $f(t,S)=e^{-\frac12\sigma^2\alpha^2t}\cdot S^\alpha$.
>
> **Passo 2 — Derivate.**
> - rispetto a $t$ (si deriva solo l'esponenziale): $\frac{\partial f}{\partial t}=-\frac12\sigma^2\alpha^2\,e^{-\frac12\sigma^2\alpha^2t}\,S^\alpha$;
> - rispetto a $S$ (regola della potenza): $\frac{\partial f}{\partial S}=e^{-\frac12\sigma^2\alpha^2t}\,\alpha S^{\alpha-1}$;
> - seconda rispetto a $S$: $\frac{\partial^2f}{\partial S^2}=e^{-\frac12\sigma^2\alpha^2t}\,\alpha(\alpha-1)S^{\alpha-2}$.
>
> **Passo 3 — Formula di Itô** (Lemma 150) con $(dS)^2=\sigma^2S^2dt$:
> $$dY=-\tfrac12\sigma^2\alpha^2e^{-\frac12\sigma^2\alpha^2t}S^\alpha\,dt+\alpha e^{-\frac12\sigma^2\alpha^2t}S^{\alpha-1}\,dS+\tfrac12\alpha(\alpha-1)e^{-\frac12\sigma^2\alpha^2t}S^{\alpha-2}\,S^2\sigma^2dt.$$
>
> **Passo 4 — Sostituire $dS$ sotto $Q$:** $dS=S(\delta\,dt+\sigma\,dW^Q)$. In ogni termine compare $e^{-\frac12\sigma^2\alpha^2t}S^\alpha$ (perché $S^{\alpha-1}\cdot S=S^\alpha$ e $S^{\alpha-2}S^2=S^\alpha$), che è proprio $Y$; si raccoglie:
> $$dY=e^{-\frac12\sigma^2\alpha^2t}S^\alpha\Big(\big(-\tfrac12\sigma^2\alpha^2dt+\delta\alpha\,dt+\sigma\alpha\,dW^Q\big)+\tfrac12\alpha(\alpha-1)\sigma^2dt\Big).$$
>
> **Passo 5 — Semplificare il drift:** $-\frac12\sigma^2\alpha^2+\frac12\alpha^2\sigma^2-\frac12\alpha\sigma^2=-\frac12\alpha\sigma^2$. I termini in $\alpha^2$ si cancellano: è proprio il motivo per cui c'è il fattore $e^{-\frac12\sigma^2\alpha^2t}$.
> $$dY=Y(t)\Big(\big(\delta\alpha-\tfrac12\alpha\sigma^2\big)dt+\sigma\alpha\,dW^Q(t)\Big).$$
>
> **Passo 6 — Conclusione.** È della forma $dY=Y(\text{costante}\,dt+\text{costante}\,dW^Q)$, quindi $Y$ è **lognormale** sotto $Q$ con drift risk-neutral
> $$\mu^Q_Y=\alpha\big(\delta-\tfrac12\sigma^2\big)=\alpha\big(0.02-\tfrac12\cdot0.1^2\big)=0.015\,\alpha.$$

**3.** Consider the European derivative on $S$ whose payoff at $T=1$ is $Y(1)=e^{-\frac12\sigma^2\alpha^2}(S(1))^\alpha$. Determine $\alpha$ consistent with the fact that the initial no-arbitrage price is $S_Y(0)=1.5$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo:** $S_Y(0)=\mathbb{E}^Q\big[e^{-\delta}\cdot Y(1)\big]$ (sconto per un anno).
>
> **Passo 2 — Media di un lognormale.** Dal punto 2, $Y$ è lognormale sotto $Q$ con drift $\mu^Q_Y$. Per un processo lognormale la media cresce al tasso del drift: $\mathbb{E}^Q[Y(1)]=Y(0)\,e^{\mu^Q_Y\cdot1}$. Quindi
> $$S_Y(0)=e^{-\delta}\cdot Y(0)\,e^{\mu^Q_Y\cdot1}.$$
>
> **Passo 3 — Numeri.** $Y(0)=e^{0}\cdot S(0)^\alpha=1^\alpha=1$; $\mu^Q_Y=0.015\alpha$:
> $$S_Y(0)=e^{-0.02}\cdot e^{0.015\alpha}=e^{-0.02+0.015\alpha}.$$
>
> **Passo 4 — Imporre $S_Y(0)=1.5$ e prendere il logaritmo:**
> $$e^{-0.02+0.015\alpha}=1.5\ \Rightarrow\ -0.02+0.015\alpha=\ln1.5\ \Rightarrow\ \alpha=\frac{\ln1.5+0.02}{0.015}=\mathbf{28.364}.$$

### Tutorial — Exercise 3

**Text.** $S(0)=1$, $\delta=3\%$, $\mu=7\%$, $\sigma=14\%$.

**1.** Determine the *historical probability* $P$ that a European *put* option on $S$ with strike $K=1$ closes *in the money* at $T=4$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre.** Put *in the money* ⇔ $S(4)<K$. Probabilità storica ⇒ drift $\mu$:
> $$P[S(4)<K]=P\Big[e^{(\mu-\frac{\sigma^2}{2})\cdot4+\sigma W^P(4)}<\frac{K}{S(0)}\Big].$$
>
> **Passo 2 — Logaritmo:** $P\Big[\big(\mu-\frac{\sigma^2}{2}\big)4+\sigma W^P(4)<\ln\frac{K}{S(0)}\Big]$.
>
> **Passo 3 — Standardizzare** ($W^P(4)=\sqrt4\,Z$). Qui la disuguaglianza è già "$<$", quindi non serve la simmetria:
> $$=P\Big[Z<\frac{1}{\sigma\sqrt4}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)4\Big)\Big]=N\Big(\frac{1}{\sigma\sqrt4}\Big(\ln\frac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)4\Big)\Big).$$
>
> **Passo 4 — Numeri.** $\ln1=0$; $\mu-\frac{\sigma^2}{2}=0.07-0.0098=0.0602$; $\sigma\sqrt4=0.28$:
> $$N\Big(\frac{1}{0.28}(0-0.2408)\Big)=\mathbf{N(-0.86)=0.19489}.$$

**2.** Compute the stochastic differential of $Y(t)=(S(t))^{1/3}$ with respect to both $Q$ and $P$. Is $Y$ lognormal under both? If yes, compute both the risk-neutral and the historical drift.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Funzione e derivate.** $f(t,S)=S^{1/3}$: non dipende da $t$, quindi $\frac{\partial f}{\partial t}=0$; $\frac{\partial f}{\partial S}=\frac13S^{-2/3}$; $\frac{\partial^2f}{\partial S^2}=\frac13\cdot\big(-\frac23\big)S^{-5/3}=-\frac29S^{-5/3}$.
>
> **Passo 2 — Itô** con $(dS)^2=\sigma^2S^2dt$:
> $$dY=0\cdot dt+\tfrac13S^{-2/3}\,dS+\tfrac12\Big(-\tfrac29S^{-5/3}\Big)S^2\sigma^2dt.$$
>
> **Passo 3 — Sostituire $dS=S(\delta\,dt+\sigma\,dW^Q)$ e raccogliere $S^{1/3}$.** $S^{-2/3}\cdot S=S^{1/3}$ e $S^{-5/3}S^2=S^{1/3}$; inoltre $\frac12\cdot\frac29=\frac19$:
> $$dY=S^{1/3}\Big(\tfrac13(\delta\,dt+\sigma\,dW^Q)-\tfrac19\sigma^2dt\Big)=Y(t)\Big(\big(\tfrac13\delta-\tfrac19\sigma^2\big)dt+\tfrac13\sigma\,dW^Q(t)\Big).$$
>
> **Passo 4 — Lognormale sotto $Q$** (forma $dY=Y(\text{cost}\,dt+\text{cost}\,dW)$). Drift risk-neutral:
> $$\mu^Q_Y=\tfrac13\delta-\tfrac19\sigma^2=\tfrac13\cdot0.03-\tfrac19\cdot0.14^2=\mathbf{7.8222\times10^{-3}}.$$
>
> **Passo 5 — Sotto $P$ "con passaggi simili":** si rifà tutto con $dS=S(\mu\,dt+\sigma\,dW^P)$; cambia solo $\delta\to\mu$:
> $$dY=Y(t)\Big(\big(\tfrac13\mu-\tfrac19\sigma^2\big)dt+\tfrac13\sigma\,dW^P(t)\Big),\qquad\mu^P_Y=\tfrac13\cdot0.07-\tfrac19\cdot0.14^2=\mathbf{2.1156\times10^{-2}}.$$
> La volatilità di $Y$ è $\frac\sigma3$ in entrambi i casi: cambiando misura cambia solo il drift.

**3.** Consider the European derivative with payoff $X=(S(T))^{1/3}$ at $T=4$. Compute $S_X(0)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo:** $S_X(0)=\mathbb{E}^Q\big[e^{-\delta T}(S(T))^{1/3}\big]=e^{-\delta T}\,\mathbb{E}^Q\big[(S(T))^{1/3}\big]$ (lo sconto è un numero, esce).
>
> **Passo 2 — Riconoscere $Y$.** $(S(T))^{1/3}=Y(T)$ e $Y$ è lognormale sotto $Q$ con drift $\mu^Q_Y$ (punto 2), quindi $\mathbb{E}^Q[Y(T)]=Y(0)\,e^{\mu^Q_YT}$:
> $$S_X(0)=e^{-\delta T}\cdot Y(0)\,e^{\mu^Q_Y\cdot T}=e^{-\delta T}\cdot Y(0)\,e^{(\frac13\delta-\frac19\sigma^2)T}.$$
>
> **Passo 3 — Unire gli esponenti:** $-\delta+\frac13\delta=-\frac23\delta$:
> $$S_X(0)=Y(0)\,e^{(-\frac23\delta-\frac19\sigma^2)T}=1\cdot e^{(-\frac23\cdot0.03-\frac19\cdot0.14^2)\cdot4}=\mathbf{0.91511}.$$
> ($Y(0)=S(0)^{1/3}=1$.)

**4.** Compute the buy-and-hold strategy with $B$ and $S$ such that the initial cost equals the replication cost, and whose terminal value at $T$ replicates $X$ *on average* under $P$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Incognite.** $h_0$ = unità di $B$, $h_1$ = unità di $S$, fisse dall'inizio alla fine (buy-and-hold).
>
> **Passo 2 — Due condizioni, due equazioni.**
> - costo iniziale uguale al prezzo: $h_0\cdot1+h_1\cdot S(0)=S_X(0)$;
> - replica "in media" sotto $P$: $\mathbb{E}^P\big[(S(T))^{1/3}-(h_0e^{\delta T}+h_1S(T))\big]=0$. A scadenza il conto bancario vale $h_0B(T)=h_0e^{\delta T}$ e le azioni $h_1S(T)$.
>
> **Passo 3 — Calcolare le medie storiche.** Sia $(S(t))^{1/3}$ sia $S(t)$ sono lognormali sotto $P$: $\mathbb{E}^P[(S(T))^{1/3}]=(S(0))^{1/3}e^{\mu^P_YT}$ (punto 2) e $\mathbb{E}^P[S(T)]=S(0)e^{\mu T}$ (Lemma 159). La seconda equazione diventa
> $$(S(0))^{1/3}e^{\mu^P_YT}-h_0e^{\delta T}-h_1S(0)e^{\mu T}=0.$$
>
> **Passo 4 — Sostituzione.** Dalla prima equazione $h_0=S_X(0)-h_1S(0)$; si sostituisce nella seconda:
> $$(S(0))^{1/3}e^{\mu^P_YT}-\big(S_X(0)-h_1S(0)\big)e^{\delta T}-h_1S(0)e^{\mu T}=0.$$
>
> **Passo 5 — Isolare $h_1$.** I termini con $h_1$: $h_1S(0)\big(e^{\delta T}-e^{\mu T}\big)=S_X(0)e^{\delta T}-(S(0))^{1/3}e^{\mu^P_YT}$:
> $$h_1=\frac{S_X(0)e^{\delta T}-(S(0))^{1/3}e^{\mu^P_YT}}{S(0)\big(e^{\delta T}-e^{\mu T}\big)}=\frac{0.91511\,e^{0.12}-1\cdot e^{0.084624}}{e^{0.12}-e^{0.28}}=\mathbf{0.28893}.$$
> (Numeratore $1.03179-1.08831=-0.05652$; denominatore $1.12750-1.32313=-0.19563$.)
>
> **Passo 6 —** $h_0=S_X(0)-h_1S(0)=0.91511-0.28893=\mathbf{0.62618}$.

**5.** Let $(\vartheta_0(t),\vartheta_1(t))$ be the self-financing replicating portfolio of the derivative of Point 3. Compute $\vartheta_1(0)$. Long or short on $S$ at the initial date?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scrivere il prezzo in funzione di $S(0)$.** Dal punto 3, senza sostituire $S(0)=1$:
> $$S_X(0)=e^{-\delta T}(S(0))^{1/3}e^{\mu^Q_YT}=(S(0))^{1/3}\,e^{(-\frac23\delta-\frac19\sigma^2)T}.$$
>
> **Passo 2 — Il numero di azioni è la derivata del prezzo rispetto al sottostante** (Prop. 184). L'esponenziale è una costante; la derivata di $S^{1/3}$ è $\frac13S^{-2/3}$:
> $$\vartheta_1(0)=\frac{\partial S_X(0)}{\partial S(0)}=\frac13(S(0))^{-2/3}\,e^{(-\frac23\delta-\frac19\sigma^2)T}>0.$$
>
> **Passo 3 — Segno.** Potenze di numeri positivi ed esponenziali sono positivi ⇒ $\vartheta_1(0)>0$ ⇒ la strategia replicante è inizialmente **lunga** su $S$. (Numericamente $\frac13\cdot0.91511=0.3050$; è diverso dall'$h_1$ del punto 4, perché il buy-and-hold replica solo in media.)

### Tutorial — Exercise 4

**Text.** $S(0)=1$, $\delta=2\%$, $\mu=6\%$, $\sigma=16\%$, $T=9$.

**1.** Determine the historical probability that a European *put* option with strike $K=1$ closes *out of the money* at $T$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre.** Put *out of the money* ⇔ $S(T)>K$:
> $$P[S(T)>K]=P\Big[e^{(\mu-\frac{\sigma^2}{2})T+\sigma W_T}>\frac{K}{S(0)}\Big]=P\Big[\big(\mu-\tfrac{\sigma^2}{2}\big)T+\sigma W_T>\ln\tfrac{K}{S(0)}\Big].$$
>
> **Passo 2 — Standardizzare e usare la simmetria** ($P[Z>a]=P[Z<-a]$):
> $$=P\Big[Z>\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=N\Big(-\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big).$$
>
> **Passo 3 — Numeri.** $\mu-\frac{\sigma^2}{2}=0.06-0.0128=0.0472$; $\sigma\sqrt9=0.48$:
> $$N\Big(-\frac{1}{0.48}(0-0.0472\cdot9)\Big)=\mathbf{N(0.885)=0.81192}.$$

**2.** Find $A\in\mathbb{R}$ such that $Q[\ln S(T)+A>0]=0.5$. Compute the historical probability of the event $\{\ln S(T)+A>0\}$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scrivere $\ln S(T)$ sotto $Q$.** Dalla soluzione di Black–Scholes, $\ln S(T)=\ln S(0)+\big(\delta-\frac{\sigma^2}{2}\big)T+\sigma W^Q(T)$:
> $$Q\Big[\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(T)+A>0\Big]=0.5.$$
>
> **Passo 2 — Standardizzare.** $W^Q(T)=\sqrt T\,Z^Q$, $Z^Q\sim N(0,1)$ sotto $Q$; si isola $Z^Q$:
> $$Q\Big[Z^Q>\Big(-A-\ln S(0)-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\frac{1}{\sigma\sqrt T}\Big]=0.5.$$
>
> **Passo 3 — Quando una normale standard supera una soglia con probabilità $0.5$?** Solo se la soglia è $0$ (la mediana di $Z^Q$ è 0). Quindi
> $$\Big(-A-\ln S(0)-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\frac{1}{\sigma\sqrt T}=0\ \Rightarrow\ A=-\ln S(0)-\big(\delta-\tfrac{\sigma^2}{2}\big)T.$$
>
> **Passo 4 — Numeri:** $A=-\ln1-\big(0.02-\frac{0.16^2}{2}\big)\cdot9=-0.0072\cdot9=\mathbf{-0.0648}$.
>
> **Passo 5 — Probabilità storica dello stesso evento.** Si rifà lo stesso conto **sotto $P$** (drift $\mu$), con $A=-0.0648$ ormai fissato:
> $$P[\ln S(T)+A>0]=P\Big[\ln S(0)+\big(\mu-\tfrac{\sigma^2}{2}\big)T+\sigma\sqrt TZ+A>0\Big]=P\Big[Z>-\Big(A+\ln S(0)+\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\frac{1}{\sigma\sqrt T}\Big].$$
>
> **Passo 6 — Numeri e simmetria:**
> $$=P\Big[Z>-\big(-0.0648+0+0.0472\cdot9\big)\tfrac{1}{0.48}\Big]=P\Big[Z<\big(-0.0648+0.4248\big)\tfrac1{0.48}\Big]=\mathbf{N(0.75)=0.77337}.$$
> È più di $0.5$ perché sotto $P$ il titolo cresce di più ($\mu>\delta$).

**3.** The payoff of a European derivative with maturity $T$ is $X=\ln S(T)$. Compute its NA price at $t=0$ and for any $t\in(0,T)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Formula del prezzo e $\ln S(T)$ sotto $Q$:**
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q[\ln S(T)|\mathcal{F}_t]=e^{-\delta(T-t)}\,\mathbb{E}^Q\Big[\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(T)\Big|\mathcal{F}_t\Big].$$
>
> **Passo 2 — Linearità.** $\ln S(0)$ e $(\delta-\frac{\sigma^2}{2})T$ sono numeri e escono; resta $\sigma\,\mathbb{E}^Q[W^Q(T)|\mathcal{F}_t]=\sigma W^Q(t)$, *perché $W^Q$ è una $Q$-martingala*:
> $$S_X(t)=e^{-\delta(T-t)}\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(t)\Big).$$
>
> **Passo 3 — In $t=0$** ($W^Q(0)=0$):
> $$S_X(0)=e^{-\delta T}\Big[\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big]=\exp(-0.02\cdot9)\Big(0+\big(0.02-\tfrac{0.16^2}{2}\big)9+0\Big)=\mathbf{0.05412}.$$
>
> **Passo 4 — Per $t\in(0,T)$, con i numeri:**
> $$S_X(t)=e^{-0.02(T-t)}\big[0.0648+0.16\,W^Q(t)\big].$$

**4.** Compute $\vartheta_1(t)$, the hedge ratio of the derivative of the previous point (number of units of $S$ to hold at $t$ to replicate it). Find $\vartheta_1(0)$ and $\vartheta_1(t)$ for $t\in(0,T)$. Prove that the replicating strategy is long on $S$ for any $t\in(0,T)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Idea.** L'hedge ratio è la derivata del prezzo rispetto a $S(t)$. Il prezzo del punto 3 però è scritto con $W^Q(t)$, non con $S(t)$: va prima **riscritto in funzione di $S(t)$**.
>
> **Passo 2 — Ricavare $W^Q(t)$ da $S(t)$.** Da $S(t)=S(0)e^{(\delta-\frac{\sigma^2}{2})t+\sigma W^Q(t)}$, prendendo il logaritmo:
> $$\ln S(0)+\sigma W^Q(t)=\ln S(t)-\big(\delta-\tfrac{\sigma^2}{2}\big)t.$$
>
> **Passo 3 — Sostituire nel prezzo:**
> $$S_X(t)=e^{-\delta(T-t)}\Big[\big(\delta-\tfrac{\sigma^2}{2}\big)T+\ln S(t)-\big(\delta-\tfrac{\sigma^2}{2}\big)t\Big]=e^{-\delta(T-t)}\Big[\big(\delta-\tfrac{\sigma^2}{2}\big)(T-t)+\ln S(t)\Big]=F(t,S(t)),$$
> con la funzione deterministica $F(t,S)=e^{-\delta(T-t)}\big[(\delta-\frac{\sigma^2}{2})(T-t)+\ln S\big]$.
>
> **Passo 4 — Derivare rispetto a $S$** (la derivata di $\ln S$ è $\frac1S$, il resto non dipende da $S$):
> $$\vartheta_1(t)=\frac{\partial F}{\partial S}(t,S(t))=e^{-\delta(T-t)}\frac{1}{S(t)}.$$
>
> **Passo 5 — Numeri.** In $t=0$: $\vartheta_1(0)=e^{-0.02\cdot9}\frac{1}{S(0)}=\exp(-0.18)=\mathbf{0.83527}$. Per $t$ generico: $\vartheta_1(t)=e^{-0.02(9-t)}\frac{1}{S(t)}$.
>
> **Passo 6 — Segno.** L'esponenziale è positivo e $S(t)>0$ ⇒ $\vartheta_1(t)>0$ per ogni $t$ e ogni valore di $S(t)$: la strategia replicante è **sempre lunga** su $S$.

### Tutorial — Exercise 5

**Text.** $S(0)=1$, $\delta=3\%$, $\mu=8\%$, $\sigma=12\%$.

**1.** Determine the historical probability that a European *put* with strike $K=1.5$ closes *in the money* at $T=4$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre:** put in the money ⇔ $S(4)<K$:
> $$P[S(4)<K]=P\Big[\big(\mu-\tfrac{\sigma^2}{2}\big)4+\sigma W_4<\ln\tfrac{K}{S(0)}\Big]=P\Big[Z<\frac{1}{\sigma\sqrt4}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)4\Big)\Big].$$
>
> **Passo 2 — Numeri:** $\ln1.5=0.4055$; $\mu-\frac{\sigma^2}{2}=0.08-0.0072=0.0728$; $\sigma\sqrt4=0.24$:
> $$N\Big(\frac{1}{0.24}\big(0.4055-0.2912\big)\Big)=\mathbf{N(0.4761)=0.683}.$$

**2.** Apply Itô's formula to compute the stochastic differential of $Y(t)=\sqrt{(S(t))^3}$ under $Q$. Is $Y$ lognormal under $Q$? If so, find its risk-neutral drift and volatility.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Funzione.** $\sqrt{S^3}=S^{3/2}$, quindi $f(t,S)=S^{3/2}$.
>
> **Passo 2 — Derivate:** $\frac{\partial f}{\partial t}=0$; $\frac{\partial f}{\partial S}=\frac32S^{1/2}$; $\frac{\partial^2f}{\partial S^2}=\frac32\cdot\frac12S^{-1/2}=\frac34S^{-1/2}$.
>
> **Passo 3 — Itô:**
> $$dY=\tfrac32S^{1/2}\,dS+\tfrac12\cdot\tfrac34S^{-1/2}\cdot S^2\sigma^2dt.$$
>
> **Passo 4 — Sostituire $dS=S(\delta\,dt+\sigma\,dW^Q)$ e raccogliere $S^{3/2}$:**
> $$dY=S^{3/2}\Big(\big(\tfrac32\delta\,dt+\tfrac32\sigma\,dW^Q\big)+\tfrac12\cdot\tfrac34\sigma^2dt\Big)=Y(t)\Big(\big(\tfrac32\delta+\tfrac38\sigma^2\big)dt+\tfrac32\sigma\,dW^Q(t)\Big).$$
>
> **Passo 5 — Lognormale sotto $Q$**, con
> $$\mu^Q_Y=\tfrac32\delta+\tfrac38\sigma^2=\tfrac32\cdot0.03+\tfrac38\cdot0.12^2=0.045+0.0054=0.0504\ (\text{la prof arrotonda a }0.05),\qquad\sigma_Y=\tfrac32\sigma=0.18.$$

**3.** A forward on $Y$ requires the long position to buy $Y$ at $T=4$ at a delivery price $F_Y$ fixed at $t=0$ so that the initial NA price of the contract is zero. Find $F_Y$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo nullo:** $0=\mathbb{E}^Q\big[e^{-\delta T}(Y(T)-F_Y)\big]$. Si divide per $e^{-\delta T}$ e $F_Y$ (numero) esce dalla media: $F_Y=\mathbb{E}^Q[Y(T)]$.
>
> **Passo 2 — $Y$ lognormale** ⇒ $\mathbb{E}^Q[Y(T)]=Y(0)e^{\mu^Q_YT}$:
> $$F_Y=1\cdot e^{0.05\cdot4}=\mathbf{1.223}.$$
> (Con il drift esatto $0.0504$: $e^{0.2016}=1.2234$.)

**4.** A forward on $S$ requires the long position to buy $S$ at $T=4$ at a delivery price $F_S$ fixed at $t=0$ (initial price zero). Find $F_S$. Show that $\frac{\partial}{\partial\delta}F_S<\frac{\partial}{\partial\delta}F_Y$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo del forward su $S$:** stesso ragionamento ⇒ $F_S=\mathbb{E}^Q[S(T)]=S(0)e^{\delta T}$ (sotto $Q$ il titolo cresce al tasso $\delta$).
>
> **Passo 2 — Sensibilità di $F_S$:** la derivata di $e^{\delta T}$ rispetto a $\delta$ è $Te^{\delta T}$:
> $$\frac{\partial}{\partial\delta}F_S=TS(0)e^{\delta T}=4\cdot1\cdot e^{0.03\cdot4}=\mathbf{4.51}.$$
>
> **Passo 3 — Sensibilità di $F_Y$ (regola della catena):**
> $$\frac{\partial}{\partial\delta}F_Y=\frac{\partial}{\partial\delta}\Big(Y(0)e^{\mu^Q_YT}\Big)=Y(0)e^{\mu^Q_YT}\,T\,\frac{\partial\mu^Q_Y}{\partial\delta},\qquad\frac{\partial\mu^Q_Y}{\partial\delta}=\frac{\partial}{\partial\delta}\Big(\tfrac32\delta+\tfrac38\sigma^2\Big)=\tfrac32.$$
>
> **Passo 4 — Numeri:** $\frac{\partial}{\partial\delta}F_Y=e^{0.05\cdot4}\cdot4\cdot\frac32=\mathbf{7.328}$ (con il drift esatto $7.340$).
>
> **Passo 5 — Conclusione.** $4.51<7.328$ ⇒ la disuguaglianza è verificata. Intuizione: $Y=S^{3/2}$ "amplifica" il titolo, quindi il suo prezzo forward reagisce di più al tasso ($\frac32$ contro $1$).

### Tutorial — Exercise 6

**Text.** $S(0)=1$, $\delta=4\%$, $\mu=6\%$, $\sigma=16\%$, $T=1$. Si userà spesso $\frac{\mu-\delta}{\sigma}=\frac{0.02}{0.16}=0.125$.

**1.** Determine the historical probability that a European *put* with strike $K=1$ closes *out of the money* at $T$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre:** put out of the money ⇔ $S(T)>K$. Probabilità storica:
> $$P[S(T)>K]=P\Big[e^{(\mu-\frac{\sigma^2}{2})T+\sigma W(T)}>\frac{K}{S(0)}\Big]=P\Big[\big(\mu-\tfrac{\sigma^2}{2}\big)T+\sigma W(T)>\ln\tfrac{K}{S(0)}\Big].$$
>
> **Passo 2 — Standardizzare** ($W(T)=\sqrt TZ$) **e simmetria:**
> $$=P\Big[Z>\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=P\Big[Z<\frac{1}{\sigma\sqrt T}\Big(-\ln\tfrac{K}{S(0)}+\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big].$$
>
> **Passo 3 — Numeri:** $\frac{1}{0.16}\big(-\ln1+(0.06-\frac{0.0256}{2})\cdot1\big)=\frac{0.0472}{0.16}=0.295$ ⇒ $\mathbf{N(0.295)=0.616}$.

**2.** Consider the European derivative with payoff $X=-W(T)$, where $W$ is the historical BM driving $S$. Compute $S_X(0)$. Compute its sensitivity to $\sigma$. Is $S_X(0)$ a monotone function of $\sigma$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo:** $S_X(0)=e^{-\delta T}\,\mathbb{E}^Q[-W(T)]$.
>
> **Passo 2 — Girsanov.** $W^Q(T)=W(T)+\frac{\mu-\delta}{\sigma}T$, quindi $-W(T)=-W^Q(T)+\frac{\mu-\delta}{\sigma}T$:
> $$\mathbb{E}^Q[-W(T)]=\mathbb{E}^Q\Big[-W^Q(T)+\frac{\mu-\delta}{\sigma}T\Big]=-\mathbb{E}^Q[W^Q(T)]+\frac{\mu-\delta}{\sigma}T.$$
>
> **Passo 3 —** $W^Q(T)\sim N(0,T)$ sotto $Q$ ⇒ $\mathbb{E}^Q[W^Q(T)]=0$:
> $$\mathbb{E}^Q[-W(T)]=0+\frac{\mu-\delta}{\sigma}T=\frac{0.06-0.04}{0.16}\cdot1=0.125.$$
>
> **Passo 4 — Prezzo:** $S_X(0)=e^{-0.04\cdot1}\cdot0.125=\mathbf{0.120}$.
>
> **Perché non è zero:** sotto $P$ il payoff ha media zero, ma il prezzo si calcola sotto $Q$, dove $W$ ha un drift negativo ($-\frac{\mu-\delta}{\sigma}$), quindi $-W$ ha media positiva.
>
> **Passo 5 — Sensibilità a $\sigma$.** $S_X(0)=e^{-\delta T}\frac{\mu-\delta}{\sigma}T=e^{-\delta T}(\mu-\delta)T\cdot\frac{1}{\sigma}$, e la derivata di $\frac1\sigma$ è $-\frac{1}{\sigma^2}$:
> $$\frac{\partial}{\partial\sigma}S_X(0)=e^{-\delta T}(\mu-\delta)T\Big(-\frac{1}{\sigma^2}\Big)<0.$$
>
> **Passo 6 — Monotonia.** La derivata è negativa per ogni $\sigma>0$ (con $\mu>\delta$, $T>0$), quindi $S_X(0)$ **decresce** quando $\sigma$ cresce: è una funzione **monotona** di $\sigma$.

**3.** Compute the risk-neutral probability that the final payoff of the derivative is *positive* at $T$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Girsanov:** $Q[-W(T)>0]=Q\Big[-W^Q(T)+\frac{\mu-\delta}{\sigma}T>0\Big]=Q\Big[W^Q(T)<\frac{\mu-\delta}{\sigma}T\Big]$ (si porta $W^Q$ dall'altra parte).
>
> **Passo 2 — Standardizzare** ($W^Q(T)=\sqrt T\,Z^Q$):
> $$=Q\Big[\sqrt T\,Z^Q<\frac{\mu-\delta}{\sigma}T\Big]=Q\Big[Z^Q<\frac{\mu-\delta}{\sigma}\sqrt T\Big]=N\Big(\frac{\mu-\delta}{\sigma}\sqrt T\Big).$$
>
> **Passo 3 — Numeri:** $N\big(\frac{0.02}{0.16}\sqrt1\big)=\mathbf{N(0.125)=0.54974}$.

**4.** Let $t\in(0,T)$ and consider the event $\{-W(T)>0\}$. Rewrite it with a normal $\mathcal{F}_t$-measurable r.v. and a normal r.v. independent of $\mathcal{F}_t$ (under $Q$). Use this decomposition to compute the $\mathcal{F}_t$-conditional RN probability of the event in terms of $W^Q(t)$ and in terms of $S(t)$. Does it increase or decrease if $S(t)$ increases?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Riscrivere l'evento** (come al punto 3) e poi sottrarre $W^Q(t)$ da entrambi i lati:
> $$\{-W(T)>0\}=\Big\{W^Q(T)<\frac{\mu-\delta}{\sigma}T\Big\}=\Big\{\underbrace{W^Q(T)-W^Q(t)}_{\text{indip. da }\mathcal{F}_t}<\frac{\mu-\delta}{\sigma}T-\underbrace{W^Q(t)}_{\mathcal{F}_t\text{-misurabile}}\Big\}.$$
> Entrambi sono normali: l'incremento è $N(0,T-t)$, $W^Q(t)$ è $N(0,t)$ ma in $t$ è noto.
>
> **Passo 2 — Probabilità condizionata.** In $t$ si conosce $W^Q(t)$: lo si chiama $x$ e lo si tratta come un numero. L'incremento è indipendente da $\mathcal{F}_t$, quindi si scrive $Z^Q\sqrt{T-t}$:
> $$Q_t[-W(T)>0]=Q\Big[Z^Q\sqrt{T-t}<\frac{\mu-\delta}{\sigma}T-x\Big]=Q\Big[Z^Q<\frac{\frac{\mu-\delta}{\sigma}T-x}{\sqrt{T-t}}\Big]=N\Big(\frac{\frac{\mu-\delta}{\sigma}T-x}{\sqrt{T-t}}\Big).$$
> Con i numeri: $N\Big(\frac{0.125-x}{\sqrt{1-t}}\Big)$, con $x=W^Q(t)$.
>
> **Passo 3 — Come dipende da $x$.** $x$ compare con il segno meno nell'argomento e $N$ è crescente ⇒ la probabilità è **decrescente** in $x=W^Q(t)$.
>
> **Passo 4 — Passare a $S(t)$.** Da $S(t)=S(0)e^{(\delta-\frac{\sigma^2}{2})t+\sigma W^Q(t)}$:
> $$x=W^Q(t)=\frac1\sigma\Big(\ln\frac{S(t)}{S(0)}-\big(\delta-\tfrac{\sigma^2}{2}\big)t\Big),\qquad Q_t[-W(T)>0]=N\left(\frac{0.125-\frac{1}{\sigma}\Big(\ln\frac{S(t)}{S(0)}-\big(\delta-\frac{\sigma^2}{2}\big)t\Big)}{\sqrt{1-t}}\right).$$
>
> **Passo 5 — Dimostrazione formale (regola della catena).** Sia $y=S(t)$. Allora $\frac{\partial x}{\partial y}=\frac1\sigma\cdot\frac1y>0$ e
> $$\frac{\partial}{\partial y}Q_t[-W(T)>0]=f_{N(0,1)}\Big(\frac{0.125-x}{\sqrt{1-t}}\Big)\cdot\Big(-\frac{1}{\sqrt{1-t}}\Big)\cdot\frac1\sigma\frac1y<0,$$
> dove $f_{N(0,1)}>0$ è la densità normale. Quindi se $S(t)$ **aumenta**, la probabilità **diminuisce**. Intuizione: $S$ alto vuol dire $W$ alto, quindi è meno probabile che $W(T)$ finisca negativo.

**5.** Compute $S_X(t)$, the NA price of the derivative of Point 2 at any $t\in(0,T)$, in terms of $S(t)$.

> **Soluzione ufficiale, passo per passo.** *(Il testo lo chiama "digital derivative", ma il payoff è $X=-W(T)$, lineare: la soluzione ufficiale lo tratta così.)*
>
> **Passo 1 — Prezzo e Girsanov:**
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q_t[-W(T)]=e^{-\delta(T-t)}\mathbb{E}^Q_t\Big[-W^Q(T)+\frac{\mu-\delta}{\sigma}T\Big]=-e^{-\delta(T-t)}\mathbb{E}^Q_t[W^Q(T)]+e^{-\delta(T-t)}\frac{\mu-\delta}{\sigma}T.$$
>
> **Passo 2 — Martingala:** $\mathbb{E}^Q_t[W^Q(T)]=W^Q(t)$:
> $$S_X(t)=-e^{-\delta(T-t)}W^Q(t)+e^{-\delta(T-t)}\frac{\mu-\delta}{\sigma}T.$$
>
> **Passo 3 — In funzione di $S(t)$**, sostituendo $x=W^Q(t)=\frac1\sigma\big(\ln\frac{S(t)}{S(0)}-(\delta-\frac{\sigma^2}{2})t\big)$:
> $$S_X(t)=e^{-0.04(1-t)}(-x+0.125),\qquad x=\frac{1}{0.16}\big(\ln S(t)-0.0272\,t\big)=6.25\,(\ln S(t)-0.0272\,t),$$
> perché $\delta-\frac{\sigma^2}{2}=0.04-0.0128=0.0272$ e $S(0)=1$.

### Tutorial — Exercise 7

**Text.** $S(0)=1$, $\delta=1\%$, $\mu=6\%$, $\sigma=10\%$, $T=2$. The derivative pays $X(\frac T2)=1000\cdot\ln S(\frac T2)$ at $t=\frac T2$, $X(T)=1000\cdot\ln S(T)$ at $t=T$, and $X(t)=0$ for all other $t$.

**1.** Compute $S_X(0)$, the NA price of the derivative at $t=0$. If $\sigma$ increases, does $S_X(0)$ increase or decrease?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Due flussi, due sconti.** Il derivato paga due volte: si prezza ogni flusso con la sua data di pagamento e si sommano (linearità):
> $$S_X(0)=e^{-\delta\frac T2}\,\mathbb{E}^Q\Big[1000\ln S\big(\tfrac T2\big)\Big]+e^{-\delta T}\,\mathbb{E}^Q\big[1000\ln S(T)\big].$$
>
> **Passo 2 — $\ln S$ sotto $Q$** a ciascuna data ($\ln S(\tau)=\ln S(0)+(\delta-\frac{\sigma^2}{2})\tau+\sigma W^Q(\tau)$):
> $$=e^{-\delta\frac T2}\mathbb{E}^Q\Big[1000\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2+\sigma W^Q\big(\tfrac T2\big)\Big)\Big]+e^{-\delta T}\mathbb{E}^Q\Big[1000\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(T)\Big)\Big].$$
>
> **Passo 3 — Medie.** $W^Q(T)$ e $W^Q(\frac T2)$ hanno media zero sotto $Q$; il resto è deterministico:
> $$S_X(0)=e^{-\delta\frac T2}\Big[1000\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2\Big)\Big]+e^{-\delta T}\Big[1000\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\Big].$$
>
> **Passo 4 — Numeri.** $\ln1=0$; $\delta-\frac{\sigma^2}{2}=0.01-0.005=0.005$; $\frac T2=1$:
> $$S_X(0)=e^{-0.01}\cdot1000\cdot0.005\cdot1+e^{-0.02}\cdot1000\cdot0.005\cdot2=1000\cdot0.01475=\mathbf{14.75}.$$
>
> **Passo 5 — Derivata rispetto a $\sigma$.** $\sigma$ compare solo in $-\frac{\sigma^2}{2}$, la cui derivata è $-\sigma$:
> $$\frac{\partial}{\partial\sigma}S_X(0)=1000\Big(e^{-\delta\frac T2}(-\sigma)\frac T2+e^{-\delta T}(-\sigma)T\Big)<0.$$
> Quindi $S_X(0)$ **diminuisce** se $\sigma$ aumenta.

**2.** Compute $S_X(t)$ in terms of $S(t)$ for $t\in(\frac T2,T)$; compute $S_X(t)$ in terms of $S(t)$ for $t\in(0,\frac T2)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Caso $t\in(\frac T2,T)$.**
>
> **Passo 1 — Quali flussi restano.** Il flusso di $\frac T2$ è già stato pagato: resta solo quello in $T$:
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q_t[X(T)].$$
>
> **Passo 2 — Media condizionata.** $\ln S(0)$ e il drift sono numeri; $\mathbb{E}^Q_t[W^Q(T)]=W^Q(t)$ (martingala):
> $$\mathbb{E}^Q_t[X(T)]=1000\,\mathbb{E}^Q_t\Big[\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(T)\Big]=1000\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(t)\Big).$$
> $$S_X(t)=1000\,e^{-\delta(T-t)}\Big(\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(t)\Big).$$
>
> **Passo 3 — Far comparire $\ln S(t)$.** Si spezza $T=t+(T-t)$; i primi tre pezzi sono esattamente $\ln S(t)$:
> $$S_X(t)=1000\,e^{-\delta(T-t)}\Big(\underbrace{\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)t+\sigma W^Q(t)}_{\ln S(t)}+\big(\delta-\tfrac{\sigma^2}{2}\big)(T-t)\Big)=1000\,e^{-0.01(2-t)}\big(\ln S(t)+0.005(2-t)\big).$$
>
> **Caso $t\in(0,\frac T2)$.**
>
> **Passo 4 — Restano entrambi i flussi**, ognuno scontato dalla sua data:
> $$S_X(t)=\mathbb{E}^Q_t\Big[e^{-\delta(\frac T2-t)}X\big(\tfrac T2\big)+e^{-\delta(T-t)}X(T)\Big]=e^{-\delta(\frac T2-t)}\mathbb{E}^Q_t\Big[X\big(\tfrac T2\big)\Big]+e^{-\delta(T-t)}\mathbb{E}^Q_t[X(T)].$$
>
> **Passo 5 — Le due medie condizionate** (stesso ragionamento del passo 2):
> $$\frac{\mathbb{E}^Q_t[X(\frac T2)]}{1000}=\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2+\sigma W^Q(t),\qquad\frac{\mathbb{E}^Q_t[X(T)]}{1000}=\ln S(0)+\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(t).$$
>
> **Passo 6 — Sostituire $W^Q(t)=\frac1\sigma\big(\ln\frac{S(t)}{S(0)}-(\delta-\frac{\sigma^2}{2})t\big)$:**
> $$S_X(t)=1000\Big(e^{-\delta(\frac T2-t)}\Big(\big(\delta-\tfrac{\sigma^2}{2}\big)\big(\tfrac T2-t\big)+\ln S(t)\Big)+e^{-\delta(T-t)}\Big(\big(\delta-\tfrac{\sigma^2}{2}\big)(T-t)+\ln S(t)\Big)\Big),$$
> cioè con i numeri
> $$S_X(t)=1000\Big(e^{-0.01(1-t)}\big(0.005(1-t)+\ln S(t)\big)+e^{-0.01(2-t)}\big(0.005(2-t)+\ln S(t)\big)\Big).$$

**3.** Find the replicating strategy of the derivative for $t\in(\frac T2,T)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Funzione prezzo** (dal punto 2): $F(t,S)=1000\,e^{-0.01(T-t)}\big(\ln S+0.005(T-t)\big)$.
>
> **Passo 2 — Azioni = derivata in $S$** (solo $\ln S$ dipende da $S$, derivata $\frac1S$):
> $$\vartheta_1(t)=\frac{\partial F}{\partial S}(t,S(t))=1000\,e^{-0.01(2-t)}\frac{1}{S(t)}\ \text{ unità di }S.$$
>
> **Passo 3 — Conto bancario.** Il valore del portafoglio deve essere il prezzo: $\vartheta_0(t)e^{\delta t}+\vartheta_1(t)S(t)=F$, quindi $\vartheta_0(t)=\big(F(t,S(t))-\vartheta_1(t)S(t)\big)e^{-\delta t}$:
> $$\vartheta_0(t)=1000\Big(e^{-0.01(2-t)}\big(\ln S(t)+0.005(2-t)\big)-e^{-0.01(2-t)}\tfrac{1}{S(t)}S(t)\Big)e^{-0.01t}$$
> $$=1000\,e^{-0.01(2-t)}\big(\ln S(t)+0.005(2-t)-1\big)e^{-0.01t}=1000\,e^{-0.01\cdot2}\big(\ln S(t)+0.005(2-t)-1\big).$$
> (Gli esponenti si sommano: $-0.01(2-t)-0.01t=-0.02$.)

**4.** Is it true that $P\big[(\ln S(\frac T2)>0)\cap(\ln S(T)>0)\big]=P\big[\ln S(\frac T2)>0\big]\cdot P\big[\ln S(T)>0\big]$? (Hint: you can answer without computing the probabilities.)

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Quando la probabilità dell'intersezione è il prodotto?** Solo se i due eventi sono **indipendenti**.
>
> **Passo 2 — Non lo sono.** Si scrive $S(T)$ partendo da $S(\frac T2)$:
> $$S(T)=S\big(\tfrac T2\big)\,e^{(\mu-\frac{\sigma^2}{2})\frac T2+\sigma(W(T)-W(\frac T2))}.$$
> $S(T)$ **contiene** $S(\frac T2)$: se $S(\frac T2)$ è alto, anche $S(T)$ tende a essere alto. La dipendenza è evidente.
>
> **Passo 3 — Conclusione.** L'uguaglianza **non vale**. (Si avrebbe indipendenza fra $\ln S(\frac T2)$ e l'*incremento* $\ln\frac{S(T)}{S(T/2)}$, non fra i due livelli.)

### Tutorial — Exercise 8

**Text.** $S(0)=1$, $\delta=2\%$, $\mu=4\%$, $\sigma=10\%$, $T=4$.

**1.** Determine the historical probability that a European *call* with strike $K=2$ closes *out of the money* at $T$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre:** call out of the money ⇔ $S(T)<K$. Probabilità storica:
> $$P[S(T)<K]=P\Big[e^{(\mu-\frac{\sigma^2}{2})T+\sigma W_T}<\frac{K}{S(0)}\Big]=P\Big[\big(\mu-\tfrac{\sigma^2}{2}\big)T+\sigma W_T<\ln\tfrac{K}{S(0)}\Big].$$
>
> **Passo 2 — Standardizzare** (la disuguaglianza è già "$<$"):
> $$=P\Big[Z<\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=N\Big(\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big).$$
>
> **Passo 3 — Numeri:** $\frac{1}{0.10\sqrt4}\big(\ln2-(0.04-0.005)\cdot4\big)=\frac{0.6931-0.14}{0.2}=2.7657$ ⇒ $\mathbf{N(2.7657)=0.99716}$.

**2.** Consider the digital option paying $X=1$ if $S(T)>S(0)$, $0$ otherwise. Compute $S_X(0)$. If $\sigma$ increases, does $S_X(0)$ increase or decrease?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo di una digitale.** Il payoff vale 1 sull'evento e 0 fuori, quindi la sua media è la probabilità dell'evento:
> $$S_X(0)=e^{-\delta T}\mathbb{E}^Q[X]=e^{-\delta T}\,Q[S(T)>S(0)].$$
>
> **Passo 2 — Calcolare $Q[S(T)>S(0)]$.** Si divide per $S(0)$ e si prende il logaritmo ($\ln1=0$):
> $$Q[S(T)>S(0)]=Q\Big[\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma W^Q(T)>0\Big]=Q\Big[\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma Z^Q\sqrt T>0\Big].$$
>
> **Passo 3 — Isolare $Z^Q$ e usare la simmetria:**
> $$=Q\Big[Z^Q>-\frac{(\delta-\frac{\sigma^2}{2})T}{\sigma\sqrt T}\Big]=Q\Big[Z^Q<\frac{(\delta-\frac{\sigma^2}{2})\sqrt T}{\sigma}\Big]=N\Big(\frac{(\delta-\frac{\sigma^2}{2})\sqrt T}{\sigma}\Big).$$
> (Si semplifica $\frac{T}{\sqrt T}=\sqrt T$.)
>
> **Passo 4 — Numeri:** $\frac{(0.02-0.005)\sqrt4}{0.10}=0.3$ ⇒ $Q=N(0.3)=0.61791$, quindi
> $$S_X(0)=e^{-0.02\cdot4}N(0.3)=0.92312\cdot0.61791=\mathbf{0.57041}.$$
>
> **Passo 5 — Derivata rispetto a $\sigma$ (regola della catena).** Si chiama $\xi$ l'argomento di $N$; la derivata di $N(\xi)$ è la densità $\frac{e^{-\xi^2/2}}{\sqrt{2\pi}}$ per la derivata di $\xi$:
> $$\frac{\partial}{\partial\sigma}S_X(0)=e^{-\delta T}\frac{e^{-\frac{\xi^2}{2}}}{\sqrt{2\pi}}\frac{\partial\xi}{\partial\sigma},\qquad\xi=\frac{(\delta-\frac{\sigma^2}{2})\sqrt T}{\sigma}=\frac{\delta\sqrt T}{\sigma}-\frac{\sigma\sqrt T}{2}.$$
>
> **Passo 6 — Segno di $\frac{\partial\xi}{\partial\sigma}$:** $\frac{\partial\xi}{\partial\sigma}=-\frac{\delta\sqrt T}{\sigma^2}-\frac{\sqrt T}{2}<0$ (entrambi i pezzi sono negativi). La densità e l'esponenziale sono positivi ⇒ $\frac{\partial}{\partial\sigma}S_X(0)<0$: il prezzo **diminuisce** se $\sigma$ aumenta.
>
> **Passo 7 — Ragionamento alternativo (senza derivate).** $\sigma$ compare solo nell'argomento $\xi$ e $N$ è crescente: $S_X(0)$ cresce con $\sigma$ se e solo se $\xi$ cresce con $\sigma$. Dal passo 6, $\xi$ decresce ⇒ $S_X(0)$ decresce.

**3.** Let $t\in(0,T)$ and consider the event $\big\{\frac{S(T)}{S(t)}>\frac{S(0)}{S(t)}\big\}$. Rewrite it with a normal $\mathcal{F}_t$-measurable r.v. and a normal r.v. independent of $\mathcal{F}_t$ under $Q$. Use this to compute its $\mathcal{F}_t$-conditional RN probability in terms of $W^Q(t)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scrivere i due rapporti con la formula di Black–Scholes sotto $Q$** ($S(0)$ si semplifica):
> $$\Big\{\frac{S(0)e^{(\delta-\frac{\sigma^2}{2})T+\sigma W^Q(T)}}{S(0)e^{(\delta-\frac{\sigma^2}{2})t+\sigma W^Q(t)}}>\frac{S(0)}{S(0)e^{(\delta-\frac{\sigma^2}{2})t+\sigma W^Q(t)}}\Big\}.$$
>
> **Passo 2 — Logaritmo** (il rapporto di esponenziali è l'esponenziale della differenza; $\ln\frac{1}{e^a}=-a$):
> $$=\Big\{\big(\delta-\tfrac{\sigma^2}{2}\big)(T-t)+\sigma\big(W^Q(T)-W^Q(t)\big)>\big(\delta-\tfrac{\sigma^2}{2}\big)(-t)-\sigma W^Q(t)\Big\}.$$
>
> **Passo 3 — Portare il drift a destra** ($(-t)-(T-t)=-T$):
> $$=\Big\{\sigma\big(W^Q(T)-W^Q(t)\big)>-\big(\delta-\tfrac{\sigma^2}{2}\big)T-\sigma W^Q(t)\Big\}.$$
> A sinistra c'è l'incremento, **normale e indipendente** da $\mathcal{F}_t$; a destra c'è $W^Q(t)$, **normale e $\mathcal{F}_t$-misurabile**.
>
> **Passo 4 — Probabilità condizionata.** $W^Q(t)=x$ è noto in $t$; l'incremento si scrive $Z^Q\sqrt{T-t}$:
> $$Q_t=Q\Big[\sigma Z^Q\sqrt{T-t}>\big(\delta-\tfrac{\sigma^2}{2}\big)(-T)-\sigma x\Big]=Q\Big[Z^Q>\frac{(\delta-\frac{\sigma^2}{2})(-T)-\sigma x}{\sigma\sqrt{T-t}}\Big].$$
>
> **Passo 5 — Simmetria** (si cambia segno all'argomento e si passa a "$<$"):
> $$=Q\Big[Z^Q<\frac{(\delta-\frac{\sigma^2}{2})T+\sigma x}{\sigma\sqrt{T-t}}\Big]=N\Big(\frac{(\delta-\frac{\sigma^2}{2})T+\sigma x}{\sigma\sqrt{T-t}}\Big),\quad x=W^Q(t).$$

**4.** Compute $S_X(t)$, the NA price of the digital option of Point 2 at any $t\in(0,T)$, in terms of $S(t)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo di una digitale in $t$ = sconto × probabilità condizionata**, e si riscrive l'evento dividendo entrambi i lati per $S(t)$ (non cambia nulla):
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q_t[X]=e^{-\delta(T-t)}Q_t[S(T)>S(0)]=e^{-\delta(T-t)}Q_t\Big[\frac{S(T)}{S(t)}>\frac{S(0)}{S(t)}\Big].$$
>
> **Passo 2 — Usare il punto 3:**
> $$S_X(t)=e^{-\delta(T-t)}N\Big(\frac{(\delta-\frac{\sigma^2}{2})T+\sigma x}{\sigma\sqrt{T-t}}\Big)=e^{-0.02(4-t)}N\Big(\frac{(0.02-\frac{0.1^2}{2})4+0.1x}{0.1\sqrt{4-t}}\Big)=e^{-0.02(4-t)}N\Big(\frac{0.06+0.1x}{0.1\sqrt{4-t}}\Big).$$
>
> **Passo 3 — In funzione di $S(t)$:** $x=W^Q(t)=\Big(\ln\frac{S(t)}{S(0)}-\big(\delta-\frac{\sigma^2}{2}\big)t\Big)\frac1\sigma$, da sostituire nella formula del passo 2.

### Tutorial — Exercise 9

**Text.** $S(0)=100$, $\delta=1\%$, $\mu=3\%$, $\sigma=10\%$, $T=1$.

**1.** Determine the *risk-neutral probability* $Q$ that a European *call* with strike $K=120$ closes *in the money* at $T$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre e scrivere $S(T)$ sotto $Q$:**
> $$Q[S(T)>K]=Q\Big[\big(\delta-\tfrac{\sigma^2}{2}\big)T+\sigma\sqrt TZ^Q>\ln\tfrac{K}{S(0)}\Big].$$
>
> **Passo 2 — Isolare $Z^Q$ e simmetria:**
> $$=Q\Big[Z^Q>\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=N\Big(-\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\Big).$$
>
> **Passo 3 — Numeri:** $-\frac{1}{0.10}\big(\ln\frac{120}{100}-(0.01-0.005)\big)=-\frac{0.1823-0.005}{0.1}$ ⇒ $\mathbf{N(-1.7732)=0.0381}$.

**2.** Consider the historical probability that a European *put* with maturity $T_p$ and strike $K=120$ closes *in the money*. Is it increasing or decreasing in $T_p$? Determine $T_p$ such that it equals $0.5$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — La probabilità in funzione di $T_p$** (put in the money ⇔ $S(T_p)<K$, drift $\mu$):
> $$P[S(T_p)<K]=P\Big[Z<\frac{1}{\sigma\sqrt{T_p}}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T_p\Big)\Big]=N\Big(\frac{1}{0.1\sqrt{T_p}}\big(\ln1.2-(0.03-0.005)T_p\big)\Big)=N\Big(\frac{1}{0.1\sqrt{T_p}}\big(0.18232-0.025\,T_p\big)\Big).$$
>
> **Passo 2 — Quando vale $0.5$?** $N(a)=0.5$ se e solo se $a=0$, cioè $0.18232-0.025\,T_p=0$ ⇒ $T_p=\frac{0.18232}{0.025}=\mathbf{7.2928}$.
>
> **Passo 3 — Monotonia.** Si moltiplica dentro la parentesi:
> $$P[S(T_p)<K]=N\Big(1.8232\frac{1}{\sqrt{T_p}}-0.25\sqrt{T_p}\Big).$$
> Il primo pezzo scende con $T_p$, il secondo (con il segno meno) anche ⇒ l'argomento è **decrescente** in $T_p$, e $N$ è crescente ⇒ la probabilità è **decrescente**. Intuizione: col passare del tempo il titolo tende a crescere e a superare 120. Il grafico ufficiale mostra la curva che scende da 1 e taglia $0.5$ proprio in $T_p=7.2928$.

**3.** Consider the derivative $Y(T)=\ln\frac{S(T)}{S(T/2)}$ at $T=1$. Compute the RN probability that $Y(T)$ is strictly positive.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scrivere $Y$** con la formula di Black–Scholes (si sottraggono gli esponenti):
> $$\ln\frac{S(T)}{S(\frac T2)}=\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2+\sigma\big(W^Q(T)-W^Q(\tfrac T2)\big)\overset{Q}{\sim}\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2+\sigma\sqrt{\tfrac T2}\,Z^Q.$$
> L'incremento dura $\frac T2$, quindi ha varianza $\frac T2$.
>
> **Passo 2 — Isolare $Z^Q$ e simmetria:**
> $$Q[Y(T)>0]=Q\Big[Z^Q>-\big(\delta-\tfrac{\sigma^2}{2}\big)\sqrt{\tfrac T2}\,\tfrac1\sigma\Big]=Q\Big[Z^Q<\big(\delta-\tfrac{\sigma^2}{2}\big)\sqrt{\tfrac T2}\,\tfrac1\sigma\Big]=N\Big(\big(\delta-\tfrac{\sigma^2}{2}\big)\sqrt{\tfrac T2}\,\tfrac1\sigma\Big).$$
>
> **Passo 3 — Numeri:** $(0.01-0.005)\sqrt{\frac12}\frac{1}{0.1}=0.03536$ ⇒ $\mathbf{N(0.03536)=0.5141}$.

**4.** Consider $X(T)=\ln\frac{S(T)}{S(T/2)}$ if $\ln\frac{S(T/2)}{S(0)}>0$, $0$ otherwise. Is $\ln\frac{S(T)}{S(T/2)}$ independent of $\ln\frac{S(T/2)}{S(0)}$ under $Q$? Compute $Q[X(T)>0]$; is it larger or smaller than $Q[Y(T)>0]$? Compute $S_X(0)$ and $S_X(\frac T2)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Indipendenza.** I due rendimenti dipendono da incrementi del BM su intervalli **disgiunti**:
> $$\ln\frac{S(\frac T2)}{S(0)}=\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2+\sigma\big(W^Q(\tfrac T2)-W^Q(0)\big),\qquad\ln\frac{S(T)}{S(\frac T2)}=\big(\delta-\tfrac{\sigma^2}{2}\big)\tfrac T2+\sigma\big(W^Q(T)-W^Q(\tfrac T2)\big).$$
> Incrementi su intervalli disgiunti sono indipendenti (Def. 141) ⇒ **sì, sono indipendenti** sotto $Q$.
>
> **Passo 2 — Quando $X(T)>0$?** Se il primo rendimento è negativo $X=0$ (non è $>0$); se è positivo $X$ è il secondo rendimento. Quindi serve
> $$\ln\frac{S(\frac T2)}{S(0)}>0\ \text{ e }\ \ln\frac{S(T)}{S(\frac T2)}>0.\qquad(*)$$
>
> **Passo 3 — Probabilità dell'intersezione = prodotto** (eventi indipendenti):
> $$Q[X(T)>0]=Q\Big[\ln\frac{S(\frac T2)}{S(0)}>0\Big]\cdot Q\Big[\ln\frac{S(T)}{S(\frac T2)}>0\Big].$$
>
> **Passo 4 — Le due probabilità sono uguali** (stessa distribuzione $N\big((\delta-\frac{\sigma^2}{2})\frac T2,\ \sigma^2\frac T2\big)$), ciascuna uguale a quella del punto 3:
> $$Q[X(T)>0]=\Big(N\Big(\big(\delta-\tfrac{\sigma^2}{2}\big)\sqrt{\tfrac T2}\tfrac1\sigma\Big)\Big)^2=N(0.03536)^2=\mathbf{0.2643}.$$
>
> **Passo 5 — Confronto.** $Q[Y(T)>0]=N(0.03536)$, mentre $Q[X(T)>0]=N(0.03536)^2$. Un numero fra 0 e 1 al quadrato diventa più piccolo ⇒ $Q[Y(T)>0]$ è **più grande** di $Q[X(T)>0]$. (Per $X$ serve una condizione in più.)
>
> **Passo 6 — Prezzo in $t=0$.** Si scrive $X$ con l'indicatrice: $X(T)=\ln\frac{S(T)}{S(\frac T2)}\cdot\mathbb{I}_{\{\ln\frac{S(T/2)}{S(0)}>0\}}$. I due fattori sono **indipendenti**, quindi la media del prodotto è il prodotto delle medie; la media di un'indicatrice è la probabilità dell'evento:
> $$S_X(0)=e^{-\delta T}\,\mathbb{E}^Q\Big[\ln\frac{S(T)}{S(\frac T2)}\Big]\cdot\mathbb{E}^Q\big[\mathbb{I}\big]=e^{-\delta T}\,\mathbb{E}^Q\Big[\ln\frac{S(T)}{S(\frac T2)}\Big]\cdot Q\Big[\ln\frac{S(\frac T2)}{S(0)}>0\Big].$$
>
> **Passo 7 — Le due medie.** L'incremento del BM ha media zero ⇒ $\mathbb{E}^Q\big[\ln\frac{S(T)}{S(T/2)}\big]=\big(\delta-\frac{\sigma^2}{2}\big)\frac T2$; la probabilità è $N(0.03536)$ (punto 3):
> $$S_X(0)=e^{-0.01\cdot1}\Big[\big(0.01-\tfrac{0.1^2}{2}\big)\tfrac12\Big]N(0.03536)=\mathbf{0.99005\cdot0.0025\cdot N(0.03536)}.$$
>
> **Passo 8 — Prezzo in $t=\frac T2$.** In $\frac T2$ si sa già se $\ln\frac{S(T/2)}{S(0)}>0$ (l'indicatrice è nota):
> - se $\le0$: l'indicatrice vale 0 ⇒ $S_X(\frac T2)=0$;
> - se $>0$: l'indicatrice vale 1 ⇒ $S_X(\frac T2)=e^{-\delta\frac T2}\mathbb{E}^Q_{T/2}\big[\ln\frac{S(T)}{S(T/2)}\big]=e^{-\delta\frac T2}\mathbb{E}^Q\big[\ln\frac{S(T)}{S(T/2)}\big]$, perché l'incremento è indipendente da $\mathcal{F}_{T/2}$. Quindi $S_X(\frac T2)=e^{-0.01\cdot\frac12}\cdot0.0025=\mathbf{2.4875\times10^{-3}}$.

**5.** Consider the two derivatives of Points 3 and 4. Compute the RN probability that $X(T)>Y(T)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Quando $X>Y$?** $X(T)=Y(T)\cdot\mathbb{I}_{\{\ln\frac{S(T/2)}{S(0)}>0\}}$. Se l'indicatrice vale 1, $X=Y$ (uguali, non "maggiore"). Se vale 0, $X=0$, che è $>Y$ solo se $Y<0$. Quindi serve: indicatrice $=0$ **e** $Y(T)<0$.
>
> **Passo 2 — Intersezione di eventi indipendenti:**
> $$Q[X(T)>Y(T)]=Q\Big[\ln\frac{S(\frac T2)}{S(0)}<0\Big]\cdot Q\Big[\ln\frac{S(T)}{S(\frac T2)}<0\Big].\qquad(**)$$
>
> **Passo 3 — Complementi.** Ognuna è $1-N(0.03536)$ (complemento della probabilità del punto 3):
> $$Q[X(T)>Y(T)]=\Big(1-N\Big(\big(\delta-\tfrac{\sigma^2}{2}\big)\sqrt{\tfrac T2}\tfrac1\sigma\Big)\Big)^2=\mathbf{(1-N(0.03536))^2}\approx0.236.$$

### Tutorial — Exercise 10

**Text.** $S(0)=20$, $\delta=2\%$, $\mu=6\%$, $\sigma=10\%$, $T=3$.

**1.** Determine $\tau>0$ such that $\mathbb{E}^P\big[\frac{S(\tau)}{S(0)}\big]=1.0942$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Media storica del titolo** (Lemma 159): $\mathbb{E}^P[S(\tau)]=S(0)e^{\mu\tau}$, quindi $\mathbb{E}^P\big[\frac{S(\tau)}{S(0)}\big]=e^{\mu\tau}$.
>
> **Passo 2 — Logaritmo:** $\mu\tau=\ln\big(\mathbb{E}^P[\frac{S(\tau)}{S(0)}]\big)$ ⇒ $\tau=\frac{\ln(1.0942)}{0.06}=\mathbf{1.5004}$.

**2.** Determine the strike $K$ of a European *call* such that the historical probability that it closes *in the money* at $T$ equals $0.5$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — La probabilità** (call in the money ⇔ $S(T)>K$, drift $\mu$, standardizzazione e simmetria come sempre):
> $$P[S(T)>K]=P\Big[Z>\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=N\Big[-\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\Big].$$
>
> **Passo 2 — $=0.5$ se e solo se l'argomento di $N$ è zero:**
> $$\ln\frac{K}{S(0)}=\big(\mu-\tfrac{\sigma^2}{2}\big)T\ \Rightarrow\ K=S(0)\exp\Big(\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)=20\exp\big((0.06-0.005)\cdot3\big)=\mathbf{23.588}.$$
> $K$ è la **mediana** di $S(T)$ sotto $P$.

**3.** With this $K$, consider the historical probability that the call closes in the money. If $\sigma$ increases, is this probability higher or lower than $0.5$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Riscrivere l'argomento separando $\sigma$.** $-\big(\mu-\frac{\sigma^2}{2}\big)T=-\mu T+\frac{\sigma^2}{2}T$, e $\frac{1}{\sigma\sqrt T}\cdot\frac{\sigma^2T}{2}=\frac{\sigma\sqrt T}{2}$:
> $$N\Big(\frac{1}{\sigma\sqrt T}\Big(-\ln\tfrac{K}{S(0)}+\mu T\Big)-\frac{\sigma\sqrt T}{2}\Big).$$
>
> **Passo 2 — Segno.** Con $K$ fissato al punto 2, $-\ln\frac{K}{S(0)}+\mu T=-0.165+0.18=0.015>0$, quindi l'argomento è $\frac{0.015}{\sqrt3}\frac1\sigma-0.866\,\sigma=0.00866\frac1\sigma-0.866\,\sigma$. Entrambi i pezzi **scendono** se $\sigma$ sale ⇒ l'argomento è decrescente in $\sigma$.
>
> **Passo 3 — Conclusione.** Con $\sigma=10\%$ l'argomento vale esattamente $0$ (probabilità $0.5$); se $\sigma$ aumenta l'argomento diventa negativo ⇒ la probabilità **scende sotto $0.5$**.
>
> **Nota sulla soluzione ufficiale:** il foglio scrive $\ln\frac{21}{20}$ al posto di $\ln\frac{K}{S(0)}=\ln\frac{23.588}{20}$ e ottiene $0.075754\frac1\sigma-0.866\sigma$. La conclusione non cambia: l'argomento è comunque decrescente in $\sigma$.

**4.** Write $(W(T))^2$ in terms of the risk-neutral Brownian motion.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Girsanov:** $W(T)=W^Q(T)-\frac{\mu-\delta}{\sigma}T$, quindi
> $$(W(T))^2=\Big(W^Q(T)-\frac{\mu-\delta}{\sigma}T\Big)^2=(W^Q(T))^2-2W^Q(T)\frac{\mu-\delta}{\sigma}T+\Big(\frac{\mu-\delta}{\sigma}T\Big)^2.$$
>
> **Passo 2 — Numeri:** $\frac{\mu-\delta}{\sigma}=\frac{0.04}{0.1}=0.4$, $\frac{\mu-\delta}{\sigma}T=1.2$:
> $$(W(T))^2=(W^Q(T))^2-2.4\,W^Q(T)+1.44.$$

**5.** A European derivative on the historical BM $W$ pays $X(T)=(W(T))^2-E$ at $T$, where $E$ is set so that the initial NA price is $0$. Find $E$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo nullo:** $S_X(0)=e^{-\delta T}\mathbb{E}^Q[(W(T))^2-E]=0$. Si divide per $e^{-\delta T}\ne0$ e $E$ (numero) esce dalla media:
> $$\mathbb{E}^Q[(W(T))^2]-E=0\ \Rightarrow\ E=\mathbb{E}^Q[(W(T))^2].$$
>
> **Passo 2 — Usare il punto 4 e le proprietà di $W^Q$** ($\mathbb{E}^Q[(W^Q(T))^2]=T$, $\mathbb{E}^Q[W^Q(T)]=0$):
> $$E=\mathbb{E}^Q\big[(W^Q(T))^2\big]-2.4\,\mathbb{E}^Q[W^Q(T)]+1.44=T-2.4\cdot0+1.44=3+1.44=\mathbf{4.44}.$$

**6.** Determine the historical probability that a long position on the previous derivative has a positive terminal payoff.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Sotto $P$** il BM storico è standard: $W(T)=\sqrt TZ$, $Z\sim N(0,1)$ sotto $P$:
> $$P\big[(W(T))^2-E>0\big]=P\big[(\sqrt TZ)^2>E\big]=P\Big[Z^2>\frac{E}{T}\Big]=P\Big[Z^2>\frac{4.44}{3}\Big].$$
>
> **Passo 2 — Un quadrato supera una soglia se il numero è "lontano da zero" da una parte o dall'altra:**
> $$=P\Big[Z>\sqrt{\tfrac{4.44}{3}}\Big]+P\Big[Z<-\sqrt{\tfrac{4.44}{3}}\Big].$$
>
> **Passo 3 — Simmetria:** le due code sono uguali:
> $$=2P\Big[Z<-\sqrt{\tfrac{4.44}{3}}\Big]=2N(-1.2166)=\mathbf{0.22376}.$$

**7.** Compute $\mathbb{E}^Q_t[(W^Q(T))^2]$ for any $t\in(0,T)$ in terms of $W^Q(t)$.

> **Soluzione ufficiale, passo per passo.** Stesso trucco dell'Esercizio 1.3(d): $W^Q(T)=(W^Q(T)-W^Q(t))+W^Q(t)$ e si sviluppa il quadrato:
> $$\mathbb{E}^Q_t\big[(W^Q(T))^2\big]=\mathbb{E}^Q_t\big[(W^Q(T)-W^Q(t))^2+W^Q(t)^2+2W^Q(t)(W^Q(T)-W^Q(t))\big]=T-t+W^Q(t)^2+0.$$
> - $T-t$: l'incremento è indipendente da $\mathcal{F}_t$ con varianza $T-t$;
> - $W^Q(t)^2$: è noto;
> - $0$: si porta fuori $W^Q(t)$ e resta la media dell'incremento, che è zero.

**8.** Compute the NA price of the derivative of Point 5 at any $t\in(0,T)$ in terms of $W^Q(t)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo e punto 4:**
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q_t[X(T)]=e^{-\delta(T-t)}\mathbb{E}^Q_t\big[\underbrace{(W^Q(T))^2-2.4W^Q(T)+1.44}_{(W(T))^2}-4.44\big].$$
>
> **Passo 2 — Linearità** ($1.44-4.44=-3$):
> $$=e^{-\delta(T-t)}\Big(\mathbb{E}^Q_t\big[(W^Q(T))^2\big]-2.4\,\mathbb{E}^Q_t\big[W^Q(T)\big]-3\Big).$$
>
> **Passo 3 — Martingala e punto 7:** $\mathbb{E}^Q_t[W^Q(T)]=W^Q(t)$ e $\mathbb{E}^Q_t[(W^Q(T))^2]=T-t+W^Q(t)^2$:
> $$S_X(t)=e^{-\delta(T-t)}\big(T-t+W^Q(t)^2-2.4W^Q(t)-3\big)=e^{-0.02(3-t)}\big(-t+W^Q(t)^2-2.4W^Q(t)\big).$$
> ($T-t-3=-t$ perché $T=3$.) Controllo: in $t=0$ dà $0$, come imposto al punto 5 ✓.

### Tutorial — Exercise 11

**Text.** $S(0)=1$, $\delta=1\%$, $\mu=6\%$, $\sigma=15\%$, $T=6$.

**1.** A European derivative has payoff $X(T)=(S(T))^3$ and trades at price $S_X(t)=e^{\alpha(T-t)}S^3(t)$ for any $t\in[0,T]$, with $\alpha$ constant. Imposing the BS PDE on $S_X(t)$, find $\alpha$ such that no-arbitrage is preserved.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Cosa bisogna verificare.** Il prezzo preserva il non arbitraggio se la funzione prezzo $F(t,S)=e^{\alpha(T-t)}S^3$ soddisfa la PDE di Black–Scholes (Prop. 182):
> $$\frac{\partial F}{\partial t}+\frac{\partial F}{\partial S}\,\delta S+\frac12\frac{\partial^2F}{\partial S^2}\,\sigma^2S^2=\delta F,\qquad F(T,S)=f(S),$$
> per ogni $S>0$ e $t\in[0,T]$. La condizione finale è già vera: $F(T,S)=e^0S^3=S^3$.
>
> **Passo 2 — Derivate:**
> $$\frac{\partial F}{\partial t}=-\alpha e^{\alpha(T-t)}S^3,\qquad\frac{\partial F}{\partial S}=3e^{\alpha(T-t)}S^2,\qquad\frac{\partial^2F}{\partial S^2}=6e^{\alpha(T-t)}S.$$
>
> **Passo 3 — Sostituire nella PDE:**
> $$-\alpha e^{\alpha(T-t)}S^3+3e^{\alpha(T-t)}S^2\cdot\delta S+\tfrac12\,6e^{\alpha(T-t)}S\cdot\sigma^2S^2=\delta e^{\alpha(T-t)}S^3.$$
>
> **Passo 4 — Semplificare.** In ogni termine c'è $e^{\alpha(T-t)}S^3$; si divide:
> $$-\alpha+3\delta+\tfrac12\cdot6\sigma^2=\delta\ \Rightarrow\ \alpha=2\delta+3\sigma^2=2\cdot0.01+3\cdot0.15^2=\mathbf{0.0875}.$$

**2.** Compute the replicating strategy $(\vartheta_0(t),\vartheta_1(t))$ for any $t\in[0,T]$. Is it long/short on $B$ and $S$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Azioni = derivata in $S$** (Prop. 184): $\vartheta_1(t)=\frac{\partial F}{\partial S}(t,S(t))=3e^{\alpha(T-t)}S(t)^2$.
>
> **Passo 2 — Conto bancario.** Il valore del portafoglio è il prezzo: $\vartheta_0(t)e^{\delta t}+\vartheta_1(t)S(t)=F$, quindi
> $$\vartheta_0(t)e^{\delta t}=e^{\alpha(T-t)}S(t)^3-\underbrace{3e^{\alpha(T-t)}S(t)^2}_{\vartheta_1(t)}\cdot S(t)=-2e^{\alpha(T-t)}S(t)^3.$$
>
> **Passo 3 — Numeri:**
> $$\vartheta_1(t)=3e^{0.0875(6-t)}S(t)^2>0,\qquad\vartheta_0(t)=-2e^{0.0875(6-t)}S(t)^3e^{-0.01t}<0.$$
> La strategia è **lunga $S$ e corta $B$** per ogni $t$.
>
> **Nota sulla soluzione ufficiale:** il foglio scrive $e^{0.0875(2-t)}$; con $T=6$ deve essere $e^{0.0875(6-t)}$.

**3.** Consider the NA price of the derivative of Point 1 at $t=\frac T2$. Compute the historical probability that this value is higher than the terminal payoff: $P\big[S_X(\frac T2)>(S(T))^3\big]$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scrivere il prezzo in $\frac T2$:** $S_X(\frac T2)=e^{\alpha(T-\frac T2)}S^3(\frac T2)=e^{\alpha\frac T2}S^3(\frac T2)$. Si divide per $S^3(\frac T2)$:
> $$P\Big[e^{\alpha\frac T2}S^3\big(\tfrac T2\big)>(S(T))^3\Big]=P\Big[\frac{(S(T))^3}{S^3(\frac T2)}<e^{\alpha\frac T2}\Big].$$
>
> **Passo 2 — Formula di $S$ sotto $P$** (probabilità storica) elevata al cubo; $S^3(0)$ si semplifica:
> $$=P\Big[\frac{S^3(0)e^{3(\mu-\frac{\sigma^2}{2})T+3\sigma W^P(T)}}{S^3(0)e^{3(\mu-\frac{\sigma^2}{2})\frac T2+3\sigma W^P(\frac T2)}}<e^{\alpha\frac T2}\Big]=P\Big[e^{3(\mu-\frac{\sigma^2}{2})\frac T2+3\sigma(W^P(T)-W^P(\frac T2))}<e^{\alpha\frac T2}\Big].$$
>
> **Passo 3 — Logaritmo:**
> $$=P\Big[3\big(\mu-\tfrac{\sigma^2}{2}\big)\tfrac T2+3\sigma\big(W^P(T)-W^P(\tfrac T2)\big)<\alpha\tfrac T2\Big].$$
>
> **Passo 4 — Standardizzare.** L'incremento dura $\frac T2$: $W^P(T)-W^P(\frac T2)\overset{P}{\sim}\sqrt{\frac T2}Z$. Si isola $Z$ (dividendo per $3\sigma\sqrt{T/2}$; $\frac{T/2}{\sqrt{T/2}}=\sqrt{T/2}$):
> $$=P\Big[Z<\frac{1}{3\sigma}\Big(\alpha-3\big(\mu-\tfrac{\sigma^2}{2}\big)\Big)\sqrt{\tfrac T2}\Big].$$
>
> **Passo 5 — Numeri:**
> $$=P\Big[Z<\frac{1}{3\cdot0.15}\Big(0.0875-3\big(0.06-\tfrac{0.15^2}{2}\big)\Big)\sqrt{\tfrac62}\Big]=\mathbf{N(-0.22613)=0.41055}.$$

### Tutorial — Exercise 12

**Text.** $S(0)=15$, $\delta=3\%$, $\mu=7\%$, $\sigma=15\%$, $T=4$.

**1.** Consider a *capitalized digital option* with payoff $X(T)=B(T)$ if $S(T)>K$, $0$ otherwise, with $K=10$. Determine $S_X(0)$. Is it larger or smaller than $0.5$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Scrivere il payoff con l'indicatrice:** $X(T)=B(T)\cdot\mathbb{I}_{S(T)>K}=e^{\delta T}\,\mathbb{I}_{S(T)>K}$.
>
> **Passo 2 — Prezzo:** sconto e capitalizzazione si **cancellano**:
> $$S_X(0)=e^{-\delta T}\mathbb{E}^Q\big[e^{\delta T}\mathbb{I}_{S(T)>K}\big]=\mathbb{E}^Q\big[\mathbb{I}_{S(T)>K}\big]=Q[S(T)>K].$$
>
> **Passo 3 — Calcolare $Q[S(T)>K]$** (logaritmo, standardizzare, simmetria):
> $$Q[S(T)>K]=Q\Big[Z>\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{K}{S(0)}-\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\Big]=Q\Big[Z<\frac{1}{\sigma\sqrt T}\Big(\ln\tfrac{S(0)}{K}+\big(\delta-\tfrac{\sigma^2}{2}\big)T\Big)\Big].$$
> ($-\ln\frac{K}{S(0)}=\ln\frac{S(0)}{K}$.)
>
> **Passo 4 — Numeri:** $\frac{1}{0.15\sqrt4}\big(\ln\frac{15}{10}+(0.03-0.01125)\cdot4\big)=\frac{0.4055+0.075}{0.3}=1.6016$ ⇒ $S_X(0)=N(1.6016)$.
>
> **Passo 5 — Confronto con $0.5$.** $1.6016>0$ ⇒ $N(1.6016)>N(0)=0.5$. Più precisamente $S_X(0)=\mathbf{0.94538}$.

**2.** Determine $S_X(t)$, the NA price of the digital option of Point 1, for any $t\in(0,T)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo in $t$:** lo sconto è $e^{-\delta(T-t)}$ e il payoff contiene $e^{\delta T}$; restano $e^{\delta t}$:
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q_t\big[e^{\delta T}\mathbb{I}_{S(T)>K}\big]=e^{\delta t}\,Q_t[S(T)>K].$$
>
> **Passo 2 — Dividere per $S(t)$** (noto in $t$) e scrivere il rapporto con l'incremento del BM:
> $$Q_t[S(T)>K]=Q_t\Big[\frac{S(T)}{S(t)}>\frac{K}{S(t)}\Big]=Q\Big[e^{(\delta-\frac{\sigma^2}{2})(T-t)+\sigma\sqrt{T-t}Z}>\frac{K}{s}\Big],\quad s=S(t),$$
> perché $W^Q(T)-W^Q(t)\overset{Q}{\sim}\sqrt{T-t}Z$ è indipendente da $\mathcal{F}_t$, mentre $S(t)=s$ è $\mathcal{F}_t$-misurabile.
>
> **Passo 3 — Logaritmo, standardizzare, simmetria:**
> $$=Q\Big[Z>\Big(\ln\frac Ks-\big(\delta-\tfrac{\sigma^2}{2}\big)(T-t)\Big)\frac{1}{\sigma\sqrt{T-t}}\Big]=N\Big(\Big(\ln\frac sK+\big(\delta-\tfrac{\sigma^2}{2}\big)(T-t)\Big)\frac{1}{\sigma\sqrt{T-t}}\Big).$$
>
> **Passo 4 — Numeri:**
> $$S_X(t)=e^{0.03t}\,N\Big(\Big(\ln\frac{S(t)}{10}+0.01875(4-t)\Big)\frac{1}{0.15\sqrt{4-t}}\Big).$$
>
> **Scorciatoia (proprietà di Markov):** si ottiene lo stesso risultato prendendo la formula in $t=0$, $N\big(\frac{1}{\sigma\sqrt T}(\ln\frac{S(0)}{K}+(\delta-\frac{\sigma^2}{2})T)\big)$, sostituendo $S(0)\to S(t)$ e $T\to T-t$, e moltiplicando per $e^{\delta t}$.

**3.** Compute $\frac{\partial}{\partial\sigma}S_X(0)$. Is $S_X(0)$ increasing or decreasing in $\sigma$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Regola della catena.** $S_X(0)=N(\xi)$ con $\xi=\frac{1}{\sigma\sqrt T}\big(\ln\frac{S(0)}{K}+(\delta-\frac{\sigma^2}{2})T\big)$:
> $$\frac{\partial}{\partial\sigma}S_X(0)=f_{N(0,1)}(\xi)\,\frac{\partial\xi}{\partial\sigma},\qquad f_{N(0,1)}(\xi)=\frac{1}{\sqrt{2\pi}}e^{-\frac{\xi^2}{2}}>0.$$
> (Il foglio ufficiale scrive $\frac{\partial}{\partial T}$ nella prima riga, ma è un refuso: si deriva rispetto a $\sigma$.)
>
> **Passo 2 — Riscrivere $\xi$ separando $\sigma$:**
> $$\xi=\frac{1}{\sigma\sqrt T}\ln\frac{S(0)}{K}+\frac{\delta}{\sigma}\sqrt T-\frac\sigma2\sqrt T.$$
>
> **Passo 3 — Derivare termine per termine** (la derivata di $\frac1\sigma$ è $-\frac{1}{\sigma^2}$):
> $$\frac{\partial\xi}{\partial\sigma}=-\frac{1}{\sigma^2\sqrt T}\ln\frac{S(0)}{K}-\frac{\delta}{\sigma^2}\sqrt T-\frac{\sqrt T}{2}=-\frac{1}{\sigma^2}\Big(\frac{\ln1.5}{2}+0.03\cdot2\Big)-1=-\frac{0.26274}{\sigma^2}-1<0.$$
>
> **Passo 4 — Segno del prodotto.** Densità positiva × derivata negativa ⇒ $\frac{\partial}{\partial\sigma}S_X(0)<0$: il prezzo è **decrescente** in $\sigma$. Intuizione: l'opzione è già molto "in the money" ($S(0)=15>K=10$), quindi più volatilità aumenta solo il rischio di finire sotto 10.

**4.** Determine the replicating strategy of the digital option at $t=0$. Is it long or short in $B$ and $S$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Azioni = derivata in $S(0)$** (catena come al punto 3):
> $$\vartheta_1(0)=\frac{\partial}{\partial S(0)}N(\xi)=f_{N(0,1)}(\xi)\frac{\partial\xi}{\partial S(0)},\qquad\frac{\partial\xi}{\partial S(0)}=\frac{1}{\sigma\sqrt T}\cdot\frac{K}{S(0)}\cdot\frac1K=\frac{1}{\sigma\sqrt T\,S(0)}>0.$$
> (La derivata di $\ln\frac{S(0)}{K}$ rispetto a $S(0)$ è $\frac{1}{S(0)}$.) Quindi $\vartheta_1(0)=f_{N(0,1)}(\xi)\frac{1}{\sigma\sqrt T}\frac{1}{S(0)}>0$: **lungo $S$**.
>
> **Passo 2 — Conto bancario:** $\vartheta_0(0)=S_X(0)-\vartheta_1(0)S(0)$; $S(0)$ si semplifica:
> $$\vartheta_0(0)=N(\xi)-f_{N(0,1)}(\xi)\frac{1}{\sigma\sqrt T}.$$
>
> **Passo 3 — Numeri** ($\xi=1.6016$):
> $$f_{N(0,1)}(\xi)\frac{1}{\sigma\sqrt T}=\frac{1}{\sqrt{2\pi}}e^{-\frac{1.6016^2}{2}}\frac{1}{0.15\sqrt4}=0.11064\cdot\frac{1}{0.3}=0.3688.$$
>
> **Passo 4 — Segno di $\vartheta_0$.** $N(\xi)=S_X(0)>0.5$ (punto 1), quindi $\vartheta_0(0)>0.5-0.3688>0$: **lungo anche in $B$**. (Esattamente $0.94538-0.3688=0.5766$; il numero di azioni è $\vartheta_1(0)=\frac{0.3688}{15}=0.0246$.)

### Tutorial — Exercise 13

**Text.** $S(0)=1$, $\delta=5\%$, $\mu=8\%$, $\sigma=20\%$, $T=9$.

**1.** A *forward contract* on $S$ is the agreement to buy a share of $S$ at $T$ at price $F$; its payoff is $S(T)-F$. $F$ is set at $t=0$ so that the initial NA price of the forward is zero. Find $F$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo nullo:** $\mathbb{E}^Q\big[(S(T)-F)e^{-\delta T}\big]=0$. Si divide per $e^{-\delta T}$ e $F$ (numero) esce: $F=\mathbb{E}^Q[S(T)]$.
>
> **Passo 2 — Media sotto $Q$:** il titolo cresce al tasso $\delta$ ⇒ $F=S(0)e^{\delta T}=1\cdot\exp(0.05\cdot9)=\mathbf{1.5683}$.

**2.** Determine the historical probability that the forward has a positive payoff at $T$. Is this probability increasing or decreasing as $\sigma$ increases?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Tradurre:** payoff positivo ⇔ $S(T)>F$. Probabilità storica ($W(T)\overset{P}{\sim}\sqrt TZ$):
> $$P[S(T)-F>0]=P\Big[\big(\mu-\tfrac{\sigma^2}{2}\big)T+\sigma\sqrt TZ>\ln\tfrac{F}{S(0)}\Big]=P\Big[Z>\Big(\ln\tfrac{F}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\frac{1}{\sigma\sqrt T}\Big].$$
>
> **Passo 2 — Simmetria e numeri:**
> $$=P\Big[Z<-\Big(\ln\frac{1.5683}{1}-\big(0.08-\tfrac{0.2^2}{2}\big)9\Big)\frac{1}{0.2\sqrt9}\Big]=P[Z<0.15]=\mathbf{N(0.15)=0.55962}.$$
>
> **Passo 3 — Semplificare l'argomento in generale.** Si scrive $\xi=\Big(-\ln\frac{F}{S(0)}+\big(\mu-\frac{\sigma^2}{2}\big)T\Big)\frac{1}{\sigma\sqrt T}$ e si sostituisce $F=S(0)e^{\delta T}$, quindi $\ln\frac{F}{S(0)}=\delta T$:
> $$\xi=\Big(-\delta T+\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\frac{1}{\sigma\sqrt T}=\Big(\mu-\delta-\frac{\sigma^2}{2}\Big)\frac{\sqrt T}{\sigma}.$$
>
> **Passo 4 — Quando la probabilità cresce con $\sigma$?** $\frac{\partial}{\partial\sigma}N(\xi)=f_{N(0,1)}(\xi)\frac{\partial\xi}{\partial\sigma}$ e la densità è positiva, quindi conta solo il segno di $\frac{\partial\xi}{\partial\sigma}$. Riscrivendo $\xi=(\mu-\delta)\frac{\sqrt T}{\sigma}-\frac{\sigma\sqrt T}{2}$:
> $$\frac{\partial\xi}{\partial\sigma}=-(\mu-\delta)\frac{\sqrt T}{\sigma^2}-\frac{\sqrt T}{2}>0\iff\frac{\delta-\mu}{\sigma^2}-\frac12>0\iff\sigma^2<2(\delta-\mu).$$
>
> **Passo 5 — Conclusione.** $2(\delta-\mu)=2(0.05-0.08)<0$ e $\sigma^2$ non può essere negativo: la condizione **non è mai soddisfatta**. Quindi la probabilità è **decrescente** in $\sigma$.

**3.** Let $\alpha>0$. Compute the risk-neutral expectation $\mathbb{E}^Q[S(T)^\alpha]$. (Recall $\mathbb{E}^Q[e^{N(a,b^2)}]=e^{a+\frac{b^2}{2}}$.)

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Elevare alla $\alpha$** la formula di $S(T)$ sotto $Q$ (l'esponente si moltiplica per $\alpha$):
> $$\mathbb{E}^Q[S(T)^\alpha]=\mathbb{E}^Q\Big[S(0)^\alpha e^{\alpha(\delta-\frac{\sigma^2}{2})T+\sigma\alpha W^Q(T)}\Big]=S(0)^\alpha\,\mathbb{E}^Q\Big[e^{\alpha(\delta-\frac{\sigma^2}{2})T+\sigma\alpha W^Q(T)}\Big].$$
>
> **Passo 2 — L'esponente è normale:** $\alpha(\delta-\frac{\sigma^2}{2})T+\sigma\alpha W^Q(T)\overset{Q}{\sim}N\big(\alpha(\delta-\frac{\sigma^2}{2})T,\ \sigma^2\alpha^2T\big)$ (moltiplicare $W^Q(T)$ per $\sigma\alpha$ moltiplica la varianza per $\sigma^2\alpha^2$).
>
> **Passo 3 — Formula della media:**
> $$\mathbb{E}^Q[S(T)^\alpha]=S(0)^\alpha\,e^{\alpha(\delta-\frac{\sigma^2}{2})T+\frac{\sigma^2\alpha^2T}{2}}.$$

**4.** Let $\alpha>0$. The payoff at $T$ of a European derivative is $X(T)=S(T)^\alpha$. Find $\alpha>0$ such that $S_X(0)=e^{0.81}$. (Use this $\alpha$ in all remaining points.)

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Prezzo** = sconto × risultato del punto 3; si raccolgono gli esponenti ($-\delta T+\alpha\delta T=-\delta(1-\alpha)T$ e $-\frac{\alpha\sigma^2T}{2}+\frac{\alpha^2\sigma^2T}{2}=-\frac{\sigma^2\alpha(1-\alpha)T}{2}$):
> $$S_X(0)=e^{-\delta T}\,S(0)^\alpha e^{\alpha(\delta-\frac{\sigma^2}{2})T+\frac{\sigma^2\alpha^2}{2}T}=S(0)^\alpha\,e^{-\delta(1-\alpha)T-\frac{\sigma^2\alpha(1-\alpha)T}{2}}.$$
>
> **Passo 2 — Imporre $=e^{0.81}$ e prendere il logaritmo** ($\ln1^\alpha=0$):
> $$0.81=-0.05(1-\alpha)9-\frac{0.2^2\alpha(1-\alpha)9}{2}=0.18\alpha^2+0.27\alpha-0.45.$$
>
> **Passo 3 — Equazione di secondo grado:** $0.18\alpha^2+0.27\alpha-1.26=0$ ⇒ radici $\alpha=-3.5$ e $\alpha=2$. Si vuole $\alpha>0$ ⇒ **$\alpha=2$**.

**5.** Find the price of the derivative of Point 4 for all $t\in[0,T]$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Far comparire $S(t)$:** $S^2(T)=S^2(t)\frac{S^2(T)}{S^2(t)}$, e $S^2(t)$ è noto in $t$, quindi esce:
> $$S_X(t)=e^{-\delta(T-t)}\mathbb{E}^Q_t[S^2(T)]=e^{-\delta(T-t)}S^2(t)\,\mathbb{E}^Q_t\Big[e^{2(\delta-\frac{\sigma^2}{2})(T-t)+2\sigma(W^Q(T)-W^Q(t))}\Big].$$
>
> **Passo 2 — L'incremento è indipendente da $\mathcal{F}_t$**, quindi la media condizionata diventa media semplice; l'esponente è $N\big(2(\delta-\frac{\sigma^2}{2})(T-t),\ (2\sigma)^2(T-t)\big)$:
> $$=e^{-\delta(T-t)}S^2(t)\,e^{2(\delta-\frac{\sigma^2}{2})(T-t)+\frac{(2\sigma)^2}{2}(T-t)}.$$
>
> **Passo 3 — Sommare gli esponenti:** $-\delta+2\delta-\sigma^2+2\sigma^2=\delta+\sigma^2$:
> $$S_X(t)=S^2(t)\,e^{(\delta+\sigma^2)(T-t)}.$$
>
> **Scorciatoia (proprietà di Markov):** nella formula del punto 3 con $\alpha=2$ si sostituiscono $S(0)\to S(t)$ e $T\to T-t$: $\mathbb{E}^Q_t[S(T)^2]=S(t)^2e^{2(\delta-\frac{\sigma^2}{2})(T-t)+2\sigma^2(T-t)}$.

**6.** Find the replicating strategy $\vartheta^R=(\vartheta^R_0(t),\vartheta^R_1(t))$ for all $t\in[0,T]$ of the derivative of Point 4. Is it long or short on $B$ and $S$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Azioni = derivata in $S(t)$:** $\vartheta^R_1(t)=\frac{\partial S_X(t)}{\partial S(t)}=2S(t)e^{(\delta+\sigma^2)(T-t)}$.
>
> **Passo 2 — Conto bancario** dal vincolo "valore = prezzo":
> $$\vartheta^R_0(t)e^{\delta t}+2S(t)e^{(\delta+\sigma^2)(T-t)}S(t)=S^2(t)e^{(\delta+\sigma^2)(T-t)}\ \Rightarrow\ \vartheta^R_0(t)=-S^2(t)e^{(\delta+\sigma^2)(T-t)}e^{-\delta t}.$$
>
> **Passo 3 — Segni:** **corta su $B$**, **lunga su $S$**.

**7.** Compute the historical probability that the terminal value of the buy-and-hold portfolio $\vartheta^{BH}(t)=\vartheta^R(0)$ for all $t\in[0,T]$ exceeds $X(T)$: $P[V_{\vartheta^{BH}}(T)>X(T)]$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Il portafoglio buy-and-hold** si "congela" al replicante di $t=0$:
> $$\vartheta^{BH}_0=\vartheta^R_0(0)=-S^2(0)e^{(\delta+\sigma^2)T}=-\exp(0.09\cdot9)=-2.2479,\qquad\vartheta^{BH}_1=\vartheta^R_1(0)=2S(0)e^{(\delta+\sigma^2)T}=4.4958.$$
>
> **Passo 2 — Riscrivere la disuguaglianza come quadratica** in $Y=S(T)$:
> $$P\big[\vartheta^{BH}_0e^{\delta T}+\vartheta^{BH}_1S(T)>S^2(T)\big]=P\big[Y^2-\vartheta^{BH}_1Y-\vartheta^{BH}_0e^{\delta T}<0\big].$$
>
> **Passo 3 — Radici dell'equazione associata:**
> $$y_{1,2}=\frac{\vartheta^{BH}_1\pm\sqrt{(\vartheta^{BH}_1)^2+4\vartheta^{BH}_0e^{\delta T}}}{2}=\frac{4.4958\pm\sqrt{4.4958^2+4(-2.2479)e^{0.45}}}{2}\ \Rightarrow\ y_1=1.0119,\ y_2=3.4839.$$
> Una parabola con coefficiente positivo è negativa **tra** le radici ⇒ la probabilità cercata è $P[y_1<S(T)<y_2]$.
>
> **Passo 4 — Trasformare in $Z$ sotto $P$** (si divide per $S(0)$, logaritmo, si isola $Z$):
> $$P\Big[\Big(\ln\tfrac{y_1}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\tfrac{1}{\sigma\sqrt T}<Z^P<\Big(\ln\tfrac{y_2}{S(0)}-\big(\mu-\tfrac{\sigma^2}{2}\big)T\Big)\tfrac{1}{\sigma\sqrt T}\Big].$$
>
> **Passo 5 — Numeri** ($(\mu-\frac{\sigma^2}{2})T=0.54$, $\sigma\sqrt T=0.6$): $P[-0.88028<Z^P<1.1803]=N(1.1803)-N(-0.88028)=\mathbf{0.69}$.

**8.** Determine the self-financing strategy $\vartheta^*$ that coincides with $\vartheta^{BH}$ over $[0,\frac T2[$ and is rebalanced only at $t=\frac T2$ with $\vartheta^*_1(t)=\vartheta^R_1(\frac T2)$ for $t\in[\frac T2,T]$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Fino a $\frac T2$** la strategia è il buy-and-hold; il suo valore in $\frac T2$ è
> $$V_{\vartheta^*}\big(\tfrac T2\big)=\vartheta^R_0(0)e^{\delta\frac T2}+\vartheta^R_1(0)S\big(\tfrac T2\big).$$
>
> **Passo 2 — Struttura della strategia:**
> $$\vartheta^*_0(t)=\begin{cases}\vartheta^R_0(0)&0\le t<\frac T2\\ \xi&\frac T2\le t\le T\end{cases}\qquad\vartheta^*_1(t)=\begin{cases}\vartheta^R_1(0)&0\le t<\frac T2\\ \vartheta^R_1(\frac T2)&\frac T2\le t\le T\end{cases}$$
> con $\vartheta^*_1(\frac T2)=\vartheta^R_1(\frac T2)=2S(\frac T2)e^{(\delta+\sigma^2)\frac T2}$ (punto 6 con $t=\frac T2$).
>
> **Passo 3 — Autofinanziamento in $\frac T2$:** nessun denaro entra o esce, quindi il valore del portafoglio vecchio paga esattamente quello nuovo:
> $$\vartheta^R_0(0)e^{\delta\frac T2}+\vartheta^R_1(0)S\big(\tfrac T2\big)=\xi e^{\delta\frac T2}+2S\big(\tfrac T2\big)e^{(\delta+\sigma^2)\frac T2}S\big(\tfrac T2\big).$$
>
> **Passo 4 — Isolare $\xi$** (si divide per $e^{\delta\frac T2}$; nell'ultimo termine $e^{(\delta+\sigma^2)\frac T2}e^{-\delta\frac T2}=e^{\sigma^2\frac T2}$):
> $$\xi=\vartheta^R_0(0)+\vartheta^R_1(0)S\big(\tfrac T2\big)e^{-\delta\frac T2}-2S^2\big(\tfrac T2\big)e^{\sigma^2\frac T2}.$$
>
> **Passo 5 — Numeri:** $\vartheta^*_1(\frac T2)=2e^{0.09\cdot4.5}S(\frac T2)=2.9986\,S(\frac T2)$ e
> $$\xi=-2.2479+4.4958\,e^{-0.225}S\big(\tfrac T2\big)-2e^{0.18}S^2\big(\tfrac T2\big)=-2.2479+3.5900\,S\big(\tfrac T2\big)-2.3944\,S^2\big(\tfrac T2\big).$$
>
> **Nota sulla soluzione ufficiale:** il foglio scrive $2.8666\,S(\frac T2)$, che è $4.4958\,e^{-0.45}$, cioè usa $e^{-\delta T}$ invece del $e^{-\delta\frac T2}$ della sua stessa formula. Il coefficiente corretto è $4.4958\,e^{-0.225}=3.5900$.

**9.** Does $\vartheta^*$ super-replicate on average under $P$ the payoff of Point 4, i.e. is $\mathbb{E}^P[V_{\vartheta^*}(T)]>\mathbb{E}^P[X(T)]$?

> **Soluzione ufficiale, passo per passo** (con i numeri corretti).
>
> **Passo 1 — Valore finale:** $V_{\vartheta^*}(T)=\xi e^{\delta T}+\vartheta^R_1(\frac T2)S(T)$. Si sostituisce $\xi$ dal punto 8 ($e^{\delta T}=e^{0.45}=1.5683$):
> $$\mathbb{E}^P[V_{\vartheta^*}(T)]=-3.5254+5.6302\,\mathbb{E}^P\big[S(\tfrac T2)\big]-3.7552\,\mathbb{E}^P\big[S^2(\tfrac T2)\big]+2.9986\,\mathbb{E}^P\big[S(\tfrac T2)S(T)\big],$$
> con $-2.2479\cdot1.5683=-3.5254$, $3.5900\cdot1.5683=5.6302$, $2.3944\cdot1.5683=3.7552$.
>
> **Passo 2 — La media del prodotto con le aspettative iterate:** prima si condiziona a $\frac T2$, dove $S(\frac T2)$ è noto ed esce:
> $$\mathbb{E}^P\big[S(\tfrac T2)S(T)\big]=\mathbb{E}^P\Big[S(\tfrac T2)\,\mathbb{E}^P_{T/2}[S(T)]\Big]=\mathbb{E}^P\Big[S^2(\tfrac T2)\,\mathbb{E}^P_{T/2}\Big[\frac{S(T)}{S(\frac T2)}\Big]\Big].$$
>
> **Passo 3 — Il rapporto dipende dall'incremento, indipendente da $\mathcal{F}_{T/2}$**, con $\sigma(W^P(T)-W^P(\frac T2))\sim N(0,\sigma^2\frac T2)$:
> $$\mathbb{E}^P_{T/2}\Big[\frac{S(T)}{S(\frac T2)}\Big]=e^{(\mu-\frac{\sigma^2}{2})\frac T2+\frac{\sigma^2}{2}\frac T2}=e^{\mu\frac T2}\ \Rightarrow\ \mathbb{E}^P\big[S(\tfrac T2)S(T)\big]=e^{\mu\frac T2}\,\mathbb{E}^P\big[S^2(\tfrac T2)\big]=1.4333\,\mathbb{E}^P\big[S^2(\tfrac T2)\big].$$
>
> **Passo 4 — Momenti di $S(\frac T2)$** (Lemma 159):
> $$\mathbb{E}^P\big[S(\tfrac T2)\big]=S(0)e^{\mu\frac T2}=e^{0.08\cdot4.5}=1.4333,\qquad\mathbb{E}^P\big[S^2(\tfrac T2)\big]=S^2(0)e^{(2\mu+\sigma^2)\frac T2}=e^{0.2\cdot4.5}=2.4596.$$
>
> **Passo 5 — Mettere insieme:**
> $$\mathbb{E}^P[V_{\vartheta^*}(T)]=-3.5254+5.6302\cdot1.4333+(2.9986\cdot1.4333-3.7552)\cdot2.4596=-3.5254+8.0698+1.3348=\mathbf{5.879}.$$
>
> **Passo 6 — Confronto con il payoff:** $\mathbb{E}^P[S^2(T)]=S^2(0)e^{(2\mu+\sigma^2)T}=e^{1.8}=\mathbf{6.0496}$.
>
> **Passo 7 — Conclusione.** $5.879<6.0496$ ⇒ $\vartheta^*$ **non** super-replica in media. (Fa comunque meglio del buy-and-hold puro, che ha $\mathbb{E}^P[V^{BH}(T)]=5.71$: ribilanciare una volta avvicina alla replica perfetta, che richiede ribilanciamento continuo.)
>
> **Nota sulla soluzione ufficiale:** il foglio ottiene $8.8339>6.0496$ e conclude che $\vartheta^*$ super-replica. Ci arriva con due errori numerici:
> - usa il coefficiente $2.8666$ del punto 8 (quindi $4.4957$ invece di $5.6302$);
> - al passo 3 scrive $2.0544=e^{\mu T}$ al posto di $e^{\mu\frac T2}=1.4333$, anche se la sua formula è proprio $e^{\mu\frac T2}$.
>
> Una simulazione Monte Carlo con 2 milioni di scenari dà $\mathbb{E}^P[V_{\vartheta^*}(T)]\approx5.89$ e conferma il valore corretto.

### Tutorial — Exercise 14

**Text.** $S(0)=1$, $\delta=1\%$, $\mu=4\%$, $\sigma=20\%$, $T=4$.

**1.** Compute the stochastic differential of $Y(t)=e^{2t}\cdot(S(t))^3$ under $P$ and under $Q$. Is $Y$ lognormal under $Q$? If so, determine its drift and volatility under $Q$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Funzione:** $\varphi(t,S)=e^{2t}\cdot S^3$, funzione deterministica del tempo e della diffusione $S$.
>
> **Passo 2 — Derivate:** $\frac{\partial\varphi}{\partial t}=2e^{2t}S^3$; $\frac{\partial\varphi}{\partial S}=3e^{2t}S^2$; $\frac{\partial^2\varphi}{\partial S^2}=6e^{2t}S$.
>
> **Passo 3 — Itô sotto $P$:**
> $$dY=2e^{2t}S^3dt+3e^{2t}S^2\,dS+\tfrac12\,6e^{2t}S\cdot\sigma^2S^2dt.$$
> Con $dS=S(\mu\,dt+\sigma\,dW)$ si raccoglie $e^{2t}S^3=Y$:
> $$dY=e^{2t}S^3\big((2+3\mu+3\sigma^2)dt+3\sigma\,dW\big)=Y(t)\big((2+3\mu+3\sigma^2)dt+3\sigma\,dW(t)\big).$$
>
> **Passo 4 — Sotto $Q$** si cambia solo il drift di $S$ ($\mu\to\delta$):
> $$dY=Y(t)\big((2+3\delta+3\sigma^2)dt+3\sigma\,dW^Q(t)\big).$$
>
> **Passo 5 — Lognormale sotto $Q$.** In forma $\frac{dY}{Y}=\mu^Q_Ydt+\sigma_YdW^Q$:
> $$\mu^Q_Y=2+3\delta+3\sigma^2=2+0.03+0.12=\mathbf{2.15},\qquad\sigma_Y=3\sigma=\mathbf{0.6}.$$
> Analogamente sotto $P$: $\mu^P_Y=2+3\mu+3\sigma^2=2.24$, stessa volatilità $0.6$.

**2.** The terminal payoff of a European derivative at $T=4$ is $X(T)=Y(T)$. Compute its NA price at $t=0$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Media di un lognormale:** $\mathbb{E}[Y(T)]=Y(0)e^{\mu_YT}$, con il drift **della misura** con cui si calcola la media: $\mathbb{E}^P[Y(T)]=Y(0)e^{\mu^P_YT}$, $\mathbb{E}^Q[Y(T)]=Y(0)e^{\mu^Q_YT}$.
>
> **Passo 2 — Prezzo (sotto $Q$):**
> $$S_X(0)=e^{-\delta T}\mathbb{E}^Q[Y(T)]=e^{-\delta T}Y(0)e^{\mu^Q_YT}=Y(0)e^{(2+2\delta+3\sigma^2)T}.$$
> ($-\delta+2+3\delta+3\sigma^2=2+2\delta+3\sigma^2$.)
>
> **Passo 3 — Numeri:** $Y(0)=e^0\cdot1^3=1$ ⇒ $S_X(0)=\exp\big((2+0.02+0.12)\cdot4\big)=e^{8.56}=\mathbf{5218.7}$.

**3.** If $\sigma$ increases, does the initial price of the derivative of Point 2 increase or decrease?

> **Soluzione ufficiale, passo per passo.** Si deriva l'esponenziale (regola della catena: la derivata di $3\sigma^2T$ è $6\sigma T$):
> $$\frac{\partial}{\partial\sigma}S_X(0)=(S(0))^3e^{(2+2\delta+3\sigma^2)T}\cdot6T\sigma>0$$
> ⇒ il prezzo **aumenta**.

**4.** Compute the replicating strategy of the derivative of Point 2 at $t=0$. Is it short/long on $S$ and $B$?

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Azioni:** $\vartheta_1(0)=\frac{\partial}{\partial S(0)}\Big((S(0))^3e^{(2+2\delta+3\sigma^2)T}\Big)=3(S(0))^2e^{(2+2\delta+3\sigma^2)T}=3e^{8.56}=\mathbf{15656}>0$ ⇒ **lungo $S$**.
>
> **Passo 2 — Conto bancario:**
> $$\vartheta_0(0)=S_X(0)-\vartheta_1(0)S(0)=(S(0))^3e^{(\cdots)T}-3(S(0))^2e^{(\cdots)T}S(0)=-2(S(0))^3e^{(2+2\delta+3\sigma^2)T}=\mathbf{-10437}<0$$
> ⇒ **corto $B$**.

**5.** Compute the NA price of the derivative of Point 2 for any $t\in(0,T)$ in terms of $S(t)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Via veloce (Markov).** Per un processo lognormale la media condizionata si ottiene da quella non condizionata sostituendo $Y(0)\to Y(t)$ e $T\to T-t$: $\mathbb{E}^Q[Y(T)|\mathcal{F}_t]=Y(t)e^{\mu^Q_Y(T-t)}$.
>
> **Passo 2 — Via formale.** Si scrive $Y(T)=\frac{Y(T)}{Y(t)}Y(t)$; $Y(t)$ è noto ed esce:
> $$S_X(t)=e^{-\delta(T-t)}Y(t)\,\mathbb{E}^Q\Big[\frac{Y(T)}{Y(t)}\Big|\mathcal{F}_t\Big]=e^{-\delta(T-t)}Y(t)\,\mathbb{E}^Q\Big[e^{(\mu^Q_Y-\frac{\sigma_Y^2}{2})(T-t)+\sigma_Y(W^Q(T)-W^Q(t))}\Big|\mathcal{F}_t\Big].$$
> L'incremento è indipendente da $\mathcal{F}_t$ e ha la stessa legge di $W^Q(T-t)$; la media è il primo momento di un lognormale che parte da 1 con drift $\mu^Q_Y$, cioè $e^{\mu^Q_Y(T-t)}$.
>
> **Passo 3 — Mettere insieme** ($Y(t)=e^{2t}S(t)^3$, $-\delta+\mu^Q_Y=2+2\delta+3\sigma^2$, $e^{2t}e^{2(T-t)}=e^{2T}$):
> $$S_X(t)=e^{-\delta(T-t)}Y(t)e^{\mu^Q_Y(T-t)}=e^{2t}S(t)^3e^{(2+2\delta+3\sigma^2)(T-t)}=S(t)^3e^{(2\delta+3\sigma^2)(T-t)}e^{2T}.$$
>
> **Passo 4 — Numeri:** $S_X(t)=S(t)^3e^{0.14(4-t)}\cdot2981$ (dove $e^{2T}=e^8=2981$).

**6.** Consider the derivative of Point 2. Find its replicating strategy for $t\in(0,T)$.

> **Soluzione ufficiale, passo per passo.**
>
> **Passo 1 — Azioni:** $\vartheta_1(t)=\frac{\partial S_X(t)}{\partial S(t)}=3(S(t))^2e^{(2\delta+3\sigma^2)(T-t)}e^{2T}>0$.
>
> **Passo 2 — Conto bancario:**
> $$\vartheta_0(t)=\big(S_X(t)-\vartheta_1(t)S(t)\big)e^{-\delta t}=\Big(S(t)^3-3S(t)^3\Big)e^{(2\delta+3\sigma^2)(T-t)}e^{2T}e^{-\delta t}=-2(S(t))^3e^{(2\delta+3\sigma^2)(T-t)}e^{2T}e^{-\delta t}<0.$$
>
> **Passo 3 —** Sempre **lungo $S$** e **corto $B$**, per ogni $t$.
