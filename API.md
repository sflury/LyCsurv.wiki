<section id="module-LyCsurv">
<span id="lycsurv-module"></span><h1>LyCsurv</h1>
<p> Module containing methods for training statistical survival models using Lyman continuum observations to predict Lyman continuum escape fractions </p>

<span id="aft"></span><h2>AFT</h2>
<dl class="py function">
<dt class="sig sig-object py" id="LyCsurv.AFT">
<span class="sig-prename descclassname"><span class="pre">LyCsurv.</span></span><span class="sig-name descname"><span class="pre">AFT</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">dat</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">resp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'f_esc(LyC)'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">verbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">intercept</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">True</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">StatsVerbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em><span class="sig-paren">)</dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>AFT</p>
</dd>
<dt>Purpose:</dt><dd><p>Perform parametric survival regression using the Accelerated Failure method
assuming a generic Weibull distribution.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">dat (<em>pandas.DataFrame</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>pandas DataFrame containing columns named
according to conventions in <cite>params.lis</cite> with values corresponding
to the galaxy sample which the user desires to fit</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">resp (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>string indicating the desired response variable. Options are
‘f_esc(LyC)’, ‘f_esc(LyA)’, ‘f(LyC)’, and ‘f(LyA)’. Default is
‘f_esc(LyC)’.</p>
</dd>
<dt class="field-even">verbose (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>boolean indicating whether to print out details of the
accelerated failure regression. Default is <cite>False</cite>.</p>
</dd>
<dt class="field-odd">intercept (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>boolean indicating whether to include an intercept in
the parametric hazard function</p>
</dd>
<dt class="field-even">StatsVerbose (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>boolean indicating whether to perform and return
statistical assessments of the model using the training set.
Default is <cite>False</cite>.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">aft_fit (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>n by 3 array containing the median, lower and
upper uncertainties corresponding to 0.16 and 0.84 quantiles</p>
</dd>
<dt class="field-even">ModAssess (<em>tuple</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>(_optional_) 4x1 tuple of model assessments
containing the R^2, adjusted R^2, RMS, and concordance index.
Only returned if <cite>StatsVerbose</cite> set to <cite>True</cite>.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<span id="coxph"></span><h2>CoxPH</h2>
<dl class="py function">
<dt class="sig sig-object py" id="LyCsurv.CoxPH">
<span class="sig-prename descclassname"><span class="pre">LyCsurv.</span></span><span class="sig-name descname"><span class="pre">CoxPH</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">dat</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">resp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'f_esc(LyC)'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">verbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">StatsVerbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em><span class="sig-paren">)</dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>CoxPH</p>
</dd>
<dt>Purpose:</dt><dd><p>Perform a Cox proportional hazards regression on the input reference data</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">dat (<em>pandas.DataFrame</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>pandas DataFrame containing columns named
according to conventions in <cite>params.lis</cite> with values corresponding
to the galaxy sample which the user desires to fit</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">resp (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>string indicating the desired response variable. Options are
‘f_esc(LyC)’, ‘f_esc(LyA)’, ‘f(LyC)’, and ‘f(LyA)’. Default is
‘f_esc(LyC)’.</p>
</dd>
<dt class="field-even">verbose (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>boolean indicating whether to print out details of the
Cox proportional hazards regression. Default is <cite>False</cite>.</p>
</dd>
<dt class="field-odd">StatsVerbose (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>boolean indicating whether to perform and return
statistical assessments of the model using the training set.
Default is <cite>False</cite>.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">cph_fit (<em>numpy.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>n by 4 array containing the median, lower and
upper uncertainties corresponding to 0.16 and 0.84 quantiles, and
an indicator of whether the survival function is always below (-1)
or above (+1) the median of the predicted distribution</p>
</dd>
<dt class="field-even">ModAssess (<em>tuple</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>(_optional_) 4x1 tuple of model assessments
containing the R^2, adjusted R^2, RMS, and concordance index.
Only returned if <cite>StatsVerbose</cite> set to <cite>True</cite>.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<span id="interpph"></span><h2>InterpPH</h2>
<dl class="py function">
<dt class="sig sig-object py" id="LyCsurv.InterpPH">
<span class="sig-prename descclassname"><span class="pre">LyCsurv.</span></span><span class="sig-name descname"><span class="pre">InterpPH</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">dat</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">part</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">base</span></span></em><span class="sig-paren">)</dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>InterpPH</p>
</dd>
<dt>Purpose:</dt><dd><p>Interpolate over the survival function for each input observation to predict
the appropriate escape fraction.</p>
</dd>
<dt>Arugments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">dat (<em>pandas.DataFrame</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>pandas DataFrame of observables used to train model</p>
</dd>
<dt class="field-even">part (**)<span class="colon">:</span></dt>
<dd class="field-even"><p>Cox partial proportional hazard values for survival function</p>
</dd>
<dt class="field-odd">base (**)<span class="colon">:</span></dt>
<dd class="field-odd"><p>predicted response corresponding to full range of observations</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">predict (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Nx3 array of response values predicted by the Cox PH
model. First row is the lower uncertainty. Middle row is the median.
Last row is the upper uncertainty.</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<span id="modassess"></span><h2>ModAssess</h2>
<dl class="py function">
<dt class="sig sig-object py" id="LyCsurv.ModAssess">
<span class="sig-prename descclassname"><span class="pre">LyCsurv.</span></span><span class="sig-name descname"><span class="pre">ModAssess</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">trn</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mod</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">cens</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">concord</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'harrell'</span></span></em><span class="sig-paren">)</dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>ModAssess</p>
</dd>
<dt>Purpose:</dt><dd><p>Assess the quality of a survival model by testing it against the training
data set (in this case, the LzLCS).</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">trn (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Nx1 array of observed values</p>
</dd>
<dt class="field-even">mod (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>Nx1 array of predicted values</p>
</dd>
<dt class="field-odd">cens (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Nx1 array of censors as booleans</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">concord (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>string indicating the method to use for concordance
calculation. Currently supports Harrell+ 1996 and Uno+ 2011 methods.
Default is ‘harrell’.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">R2  (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>R^2 metric of the residuals</p>
</dd>
<dt class="field-even">R2a (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>adjusted R^2 metric of the residuals</p>
</dd>
<dt class="field-odd">RMS (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>root-mean-square of the residuals</p>
</dd>
<dt class="field-even">C   (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>concordance index</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>


<dt class="sig sig-object py" id="LyCsurv.Train"><h2>Train</h2>
<em class="property"><span class="pre">class</span><span class="w"> </span></em><span class="sig-prename descclassname"><span class="pre">LyCsurv.</span></span><span class="sig-name descname"><span class="pre">Train</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">resp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'f_esc(LyC)'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">method</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'CoxPH'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">intercept</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">True</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">verbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em><span class="sig-paren">)</span></dt>
<dd><p>Bases: <code class="xref py py-class docutils literal notranslate"><span class="pre">object</span></code></p>
<dl class="simple">
<dt>Name:</dt><dd><p>Train</p>
</dd>
<dt>Purpose:</dt><dd><p>Train a specified survival model on reference data and assess the results.</p>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">resp (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>string indicating the desired response variable. Options are
‘f_esc(LyC)’, ‘f_esc(LyA)’, ‘f(LyC)’, and ‘f(LyA)’. Default is
‘f_esc(LyC)’.</p>
</dd>
<dt class="field-even">method (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>string indicating the method of survival analysis to be
used in the training run: ‘CoxPH’ or ‘AFT’. Default is ‘CoxPH’.</p>
</dd>
</dl>
</dd>
<dt>Attributes:</dt><dd><dl class="field-list simple">
<dt class="field-odd">train (<em>numpy.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>88x2 array containing the observed and predicted
response variable</p>
</dd>
<dt class="field-even">stats (<em>tuple</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>(_optional_) 4x1 tuple of model assessments
containing the R^2, adjusted R^2, RMS, and concordance index.
Only returned if <cite>StatsVerbose</cite> set to <cite>True</cite>.</p>
</dd>
<dt class="field-odd">resp (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>response variable (corresponds to <cite>resp</cite> input)</p>
</dd>
<dt class="field-even">meth (<em>str</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>method used for training (corresponds to <cite>method</cite> input)</p>
</dd>
</dl>
</dd>
</dl>


</dd></dl>

</section>