We consider $X(\omega) \in \mathbb{R}^p$, distributed according $\mathbb{P}_X$, to be a centered random variable with covariance matrix $\Sigma = \mathbb{E}[X X^T]$. Let also we have an i.i.d. sample $S = \{X_i\}_{i=1}^n$ of size $n$ sampled from distribution $\mathbb{P}_X$ and define the empirical analogue of the covariance matrix $\widehat{\Sigma} = \frac{1}{n} \sum_{i=1}^n X_i X_i^\top$. In the general setting of Principal Component Analysis (PCA) we are looking for a linear subspace $V \subset \mathbb{R}^p$ of dimension $d$, such that

$$V^* = \operatorname*{Arg\,Min}_{\dim(V)=d} \mathbb{E}\left[\|X - \Pi_V X\|^2\right], \tag{1}$$

where $\Pi_V : \mathbb{R}^p \mapsto \mathbb{R}^p$ is the orthogonal projection operator onto subspace $V$.

One can show that $V^{\star} = \operatorname{span}\{{e}_1, \dots, {e}_d\}$. where $e_1,\ldots,e_d$ are the $d$ eigenvectors of the covariance matrix $\Sigma$ which correspond to the $d$ largest eigenvalues $\lambda_1 \ge \lambda_2 \ge \ldots \lambda_d$. 

As far as we do not have access to the distribution $\mathbb{P}_X$ in practice, we consider the empirical version of the population problem (1):

$$\widehat{V} = \operatorname*{Arg\,Min}_{\dim(V)=d} \frac{1}{n} \sum_{i=1}^n \|X_i - \Pi_V X_i\|^2 \tag{2}$$

In this case, quite analogously, we obtain that $V = \operatorname{span}\{\widehat{e}_1, \dots, \widehat{e}_d\}$, where $e_1, \dots, e_d$ the $d$ eigenvectors of the empirical covariance matrix $\widehat{\Sigma}$ that correspond to the $d$ largest eigenvalues $\widehat{\lambda}_1 \ge \dots \ge \widehat{\lambda}_d$. Having empirical matrix $\widehat{\Sigma}$ we want to know how good can we estimate true $\Sigma$.

In this note we show the following result:

Assume ${X}$ is such that $\mathbb{E}\left[\| X \|^4\right] < \infty$. Then:
$$
			\mathbb{E}\left[\|{\hat{\Sigma} - \Sigma}\|_{F}^2\right] = \frac{1}{n} (\mathbb{E}\left[\| X \|^4\right] - \sum_{i=1}^{p}{\lambda_{i}(\Sigma^2)}) \leq  \frac{1}{n} (\mathbb{E}\left[\| X \|^4\right])
$$

Furthermore, we define the risk of projecting on the subspace $V$ as in (1) through
$$
R(V) = \mathbb{E}\left[\|X - \Pi_V X\|^2\right], \tag{3}
$$
and its empirical analogue through $\hat{R}(V)$.


For the empirical estimate $\hat{V}$ from (2) we have: 
$$
R(\hat{V}) = \mathbb{E}\left[\|X - \Pi_{\hat{V}} X\|^2\right], \tag{4}
$$
where $X\sim \mathbb{P}_{X}$ draw independently of sample $S$ and which is a random variable that depends on the distribution of sample $S$.

While not having the "best" projection subspace $V^{\star}$, we want to estimate the risk between the expectation of $V^{\star}$ and the average risk over the PCA estimator ($d$ eigenvectors corresponding to the $d$ largest eigenvalues of $\hat{\Sigma}$) of a given dimension $d$, which leads to upper bounding of the following quantity: 
$$
\mathbb{E}\left[\ R(\hat{V}) \right] - R(V^{\star})
$$

We show that the following result holds true:

Assume $\lambda_d > \lambda_{d+1}$. Then

$$\mathbb{E}\left[R(\widehat{V})\right] - R(V^*) \le \sqrt{2d}\sqrt{\mathbb{E}\left[\|\Sigma - \widehat{\Sigma}\|_F^2\right]} \le \sqrt{\frac{2d\mathbb{E}\left[\|X\|^4\right]}{n}} \tag{5}$$

$$\mathbb{E}\left[R(\widehat{V})\right] - R(V^*) \le \frac{2\mathbb{E}\left[\|\Sigma - \widehat{\Sigma}\|_F^2\right]}{\lambda_d - \lambda_{d+1}} \le \frac{2\mathbb{E}\left[\|X\|^4\right]}{n(\lambda_d - \lambda_{d+1})} \tag{6}$$

In pactice, PCA is widely used for dimensionality reduction and the consequent visualization of the data. In the note we illustrate the usage of PCA on the spectrograms of musical samples. We show that from 2 principal components only one can already differentiate between two genres of music : classical and metal. 

<p align="center">
  <img src="images/gtzan_pca_plot.png" alt="Music dataset" width="600">
</p>
