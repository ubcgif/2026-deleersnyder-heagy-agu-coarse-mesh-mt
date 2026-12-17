# Fast approach to model anomalies for MT: Balancing accuracy and computational cost with an analytical reference

_Wouter Deleersnyder and Lindsey J. Heagy_

[AGU26 Annual Meeting, GeoBurst GP42A-05](https://www.agu.org/annual-meeting)

![thumbnail](./abstract/thumbnail.png)

## Summary

Three-dimensional forward modeling of localized conductive anomalies in magnetotellurics (MT) is expensive, largely because accurate responses demand finely refined meshes. We propose a calibration strategy that sidesteps this cost. Rather than computing an accurate absolute 3D solution, we run a deliberately coarse, cheap 3D simulation of the anomalous model and correct it using the analytical solution for the homogeneous background. The correction is a ratio: the coarse-mesh anomalous response is scaled by the analytical background response divided by the coarse-mesh background response. Because the background response is known exactly, this ratio isolates and removes the systematic bias introduced by the coarse discretization (Deleersnyder and Slob, 2026).

We test the approach on a conductive sphere in a resistive halfspace. For example, a 7,088-cell mesh that on its own is a poor representation of the true response recovers the reference solution to within 2–3% across most frequencies and receiver positions once calibrated. Errors of the coarse mesh grow mostly at the highest frequencies, which the calibration strategy will remove. In the mid-frequency induction range, thin-shell eddy currents at the anomaly boundary are under-resolved by any practical mesh.

The broader implication is that accuracy for anomaly modeling need not come from an accurate absolute solution; it can be inherited from a cheap analytical solution to a simpler reference problem, provided the two simulations share very similar discretization errors. This reframes mesh design: coarseness becomes tolerable, as long as the coarse mesh and the analytical reference are evaluated consistently and their errors cancel. The result is a path toward fast 3D forward modeling, and thus potentially inversion, without the burden of highly refined meshes.

## Citation

Deleersnyder, W., and Heagy, L. J., 2026, Fast approach to model anomalies for MT: Balancing accuracy and computational cost with an analytical reference: AGU26 Annual Meeting, San Francisco, CA, 7–11 December 2026, GP42A-05.

```bibtex
@inproceedings{deleersnyder2026agu,
  author    = {Deleersnyder, Wouter and Heagy, Lindsey J.},
  title     = {Fast approach to model anomalies for {MT}: Balancing accuracy and computational cost with an analytical reference},
  booktitle = {AGU26 Annual Meeting},
  address   = {San Francisco, CA},
  year      = {2026},
  month     = dec,
  note      = {GP42A-05}
}
```
