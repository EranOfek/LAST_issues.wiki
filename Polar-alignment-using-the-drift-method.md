### Polar Alignment using the drift method

# Context

To polar align the LAST mount we can use two kinds of methods.
The first technique is the <a href="">pole method</a> and the second technique is the _drift method_ described in this page.


## Instructions

* (Optional step) Run an approximate polar alignment using the pole method.
* Run <a href="">pointing model</a>
* Run the drift scan method


```
DB = db.Db;
DB.connect;
DB.useDB('last');
% set the JD range to use the specific nights you want to use
% set also the mount number
T=DB.query('SELECT * FROM visit_images WHERE jd_start>2460715 AND jd_start<2460780 AND mountnum=1');

[Res]=celestial.coo.polar_alignment(T.m_ha./RAD, T.m_dec./RAD, T.gm_ratey, -T.gm_ratex, 30.04./RAD);
Res.BestDAlt
Res.BestDAz
```

Res.BestDAz and Res.BestDAlt contains the shifts (in degrees) you have to apply to the mount in the Az and Alt directions, respectively.
Convert this shifts to screw rotation...

