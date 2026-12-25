# Reading evaluation reports

One manifest entry and one path-level observation are different units. Several methods may share the same path. A GraphQL operation can have its own identity. The v3 development manifest has 168 entries and 135 path or operation units across five apps.

## Paired comparisons

Use reports produced by the same evaluator and manifest on the same apps, variants and access conditions. The comparator requires `path_hits` with one boolean per reference unit and checks that the counts agree with strict recall. Regenerate older reports before pairing them. The older `hits` table repeats path-level success by manifest ID. It is unsuitable for paired method-level inference.

Matching path keys cannot establish that the builds, sessions, budgets or supplied assets were identical. Preserve these separately. The path-level significance calculation treats units as independent. Shared applications and code can violate this assumption. Report per-app differences and treat intervals from five development apps as exploratory.

## Method-aware reports

The legacy `method_level`, `auth_accuracy` and `parameter_level` fields remain for continuity. The old method metric can default a missing verb to GET and credit a protocol path without checking its protocol marker. Legacy auth and parameter counts pool methods within a path.

Use `explicit_operations` for separate diagnostics. The evaluator excludes absent verbs and rows marked `method_inferred`. When a tool supplies no inference flag, a supplied method counts as stated. HTTP requires a matching verb. GraphQL and WebSocket predictions must use the matching protocol marker. An ambiguous match earns no operation credit. Denominators of zero mean the corresponding measure is undefined, even when the shared metric function emits a numeric zero.

The authentication counts require one unambiguous matched operation and a consistent boolean label and prediction. Read accuracy alongside checked and conflicting counts. The parameter recall denominator includes non-path names on missed operations, keeping names separate by method. This diagnostic ignores parameter location and type. It cannot establish schema accuracy.

These changes are pending verification on the final revision. The development fixtures have informed implementation decisions. Keep them separate from held-out evidence.
