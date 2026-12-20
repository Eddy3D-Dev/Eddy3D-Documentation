# ![](/images/icons/Comfort_Autonomy.png) Comfort Autonomy - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Comfort%20Autonomy%22)

![](/images/components/Comfort_Autonomy-crop.png)

Compute Outdoor Thermal Comfort Autonomy (OTCA) metrics from either a UTCI/PET (Simulation) Result or any hourly comfort-index tree {point}(hours) (e.g. Thermal Comfort SET*, UTCI, PET, WBGT, SPMV). Returns per-probe OTCA (%), Weighted Autonomy OTCA_w (%), Thermal Stress ΔT_ave (°C), Cold % and Hot % discomfort frequencies, Comfort Hours, and whole-space Spatial and Continuous Autonomy (%). Method: Nazarian, Acero & Norford (2019), Building and Environment 155:145-160, doi:10.1016/j.buildenv.2019.03.028.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Values |  | Either a UTCI / PET (Simulation) Result object, or a DataTree of hourly comfort-index values {point}(hours) from Thermal Comfort (SET*, UTCI, PET, WBGT, SPMV) or Deconstruct UTCI. | `Generic Data` |
| HOY |  | Optional 1-based hour(s) of year (1-8760) to restrict the evaluation to. Leave unconnected to evaluate all hours in the series. | `Integer` |
| Band |  | Acceptability band preset: Auto uses a Result's own no-thermal-stress range (or Low..High for raw numeric series); UTCI [9, 26) °C; PET (Temperate) [18, 23] °C; PET (Humid) [26, 30] °C; SET* [22.2, 25.6) °C; SPMV [-0.5, 0.5]; Custom uses [Low, High]. | `Text` |
| Low |  | Lower acceptability bound for Band = Custom (or Auto on a raw numeric series). | `Number` |
| High |  | Upper acceptability bound for Band = Custom (or Auto on a raw numeric series). | `Number` |
| Threshold | Thresh | Minimum share of selected hours (%) a probe must be comfortable to count toward Spatial and Continuous Autonomy (Nazarian et al. 2019 Sec. 2.2: 50 %). | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Comfort Autonomy | OTCA | Outdoor thermal comfort autonomy OTCA (%): share of evaluated hours inside the acceptability band, per probe. | `Number` |
| Weighted Autonomy | Weighted | Weighted comfort autonomy OTCA_w (%) per probe: OTCA scaled down by how far uncomfortable hours deviate from the band. | `Number` |
| Thermal Stress | Stress | Thermal stress indicator ΔT_ave (°C) per probe: how far evaluated hours sit outside the acceptability band on average. 0 when every hour is comfortable. | `Number` |
| Cold % | Cold | Share (%) of evaluated hours below the acceptability band, per probe. | `Number` |
| Hot % | Hot | Share (%) of evaluated hours above the acceptability band, per probe. | `Number` |
| Comfort Hours | Hours | Count of comfortable hours per probe over the selected hours. | `Integer` |
| Spatial Autonomy | Spatial | Spatial OTCA (%): share of finite probes whose OTCA meets or exceeds Threshold. | `Number` |
| Continuous Autonomy | Cont | Continuous OTCA (%): as Spatial, but a probe below Threshold earns partial credit OTCA / Threshold. | `Number` |
| Points | Pts | Probe positions carried inside a ThermalComfortResult (empty for raw number trees). | `Point` |
| Metric Type | Metric | Metric identifier ('Comfort Autonomy') for Thermal Comfort Legend and Flex Legend. | `Text` |