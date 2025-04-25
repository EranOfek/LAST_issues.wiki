### Polar Alignment using the drift method

# Context

To polar align the LAST mount, we can use two kinds of methods.
The first technique is the <a href="">pole method</a> and the second technique is the _drift method_ described in this page.

Note that a pointing model must follow each polar alignment process.

## Instructions

* (Optional step) Run an approximate polar alignment using the pole method.
* Run <a href="">pointing model</a>
* Run the drift scan method


```
DB = db.Db;
DB.connect;
DB.useDB('last');
% set the JD range to use the specific nights you want to use
MinJD = 2460715;
MaxJD = 2460780;
% set also the mount number
MountNum = 1;

XDir     = -1;  % RA direction of camera X axis
YDir     = 1;   % Dec direction of camera Y axis

Query = sprintf('SELECT * FROM visit_images WHERE jd_start>%f AND jd_start<%f AND mountnum=%d', MinJD, MaxJD, MountNum);
T=DB.query(Query);

[Res]=celestial.coo.polar_alignment(T.m_ha./RAD, T.m_dec./RAD, YDir.*T.gm_ratey, XDir.*T.gm_ratex, 'MaxScan',1);
Res.BestDAlt
Res.BestDAz
```

Res.BestDAz and Res.BestDAlt contains the shifts (in degrees) you have to apply to the mount in the Az and Alt directions, respectively.
Convert this shifts to screw rotation...

* Run <a href="">pointing model</a>

