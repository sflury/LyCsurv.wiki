<section id="module-interp_ph">
<span id="interp-ph-module"></span><h1>interp_ph module</h1>
<dl class="simple">
<dt>Name:</dt><dd><p>interp_ph</p>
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
<dl class="py function">
<dt class="sig sig-object py" id="interp_ph.interp_ph">
<span class="sig-prename descclassname"><span class="pre">interp_ph.</span></span><span class="sig-name descname"><span class="pre">interp_ph</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">dat</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">part</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">base</span></span></em><span class="sig-paren">)</dt>
<dd></dd></dl>

</section>

  <section id="module-cox_ph">
<span id="cox-ph-module"></span><h1>cox_ph module</h1>
<dl class="simple">
<dt>Name:</dt><dd><p>cox_ph</p>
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
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">cph_fit (<em>numpy.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>n by 4 array containing the median, lower and
upper uncertainties corresponding to 0.16 and 0.84 quantiles, and
an indicator of whether the survival function is always below (-1)
or above (+1) the median of the predicted distribution</p>
</dd>
</dl>
</dd>
</dl>
<dl class="py function">
<dt class="sig sig-object py" id="cox_ph.cox_ph">
<span class="sig-prename descclassname"><span class="pre">cox_ph.</span></span><span class="sig-name descname"><span class="pre">cox_ph</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">dat</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">resp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'f_esc(LyC)'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">verbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em><span class="sig-paren">)</dt>
<dd></dd></dl>

</section>

<section id="module-aft">
<span id="aft-module"></span><h1>aft module</h1>
<dl class="simple">
<dt>Name:</dt><dd><p>aft</p>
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
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">aft_fit (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>n by 3 array containing the median, lower and
upper uncertainties corresponding to 0.16 and 0.84 quantiles</p>
</dd>
</dl>
</dd>
</dl>
<dl class="py function">
<dt class="sig sig-object py" id="aft.aft">
<span class="sig-prename descclassname"><span class="pre">aft.</span></span><span class="sig-name descname"><span class="pre">aft</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">dat</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">resp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">'f_esc(LyC)'</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">verbose</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">intercept</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">True</span></span></em><span class="sig-paren">)</span></dt>
<dd></dd></dl>

</section>