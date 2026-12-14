# extended_math

A native C∆ 2027 mathematics library for cdt 0.10. Its public API has 63 functions and eight constants. It needs no foreign library or runtime package beyond the cdt standard library.

From a C∆ application, choose a cached or vendored installation.

```sh
cdt add omardev29/extended_math
cdt vendor omardev29/extended_math
```

Both expose the same imports.

```cdelta
import extended_math as math

func main() -> void:
	println(math.hypot(3.0, 4.0))
	println(math.sin(math.PI / 6.0))
	println(math.binomial(52, 5))
```

| Module | Operations |
| --- | --- |
| [Constants](src/constants.cdt) | π, τ, e, φ, half π, √2, and natural logarithms of 2 and 10 |
| [Arithmetic](src/arithmetic.cdt) | Scaled hypotenuse and distances, interpolation, remapping, smoothstep, and tolerant equality |
| [Integers](src/integers.cdt) | GCD, LCM, factorial, Fibonacci, binomial coefficients, primality, modular arithmetic, and integer square root |
| [Trigonometry](src/trig.cdt) | Radians, wrapped angles, sine, cosine, tangent, inverse functions, and sinc |
| [Exponential](src/exponential.cdt) | Exponential, logarithms, near-zero variants, powers, and hyperbolic functions |
| [Statistics](src/statistics.cdt) | Compensated sum, mean, Welford variance, covariance, correlation, regression, dot product, and Euclidean norm |
| [Special functions](src/special.cdt) | Error function, standard normal density and distribution, Lanczos log-gamma, gamma, and beta |

The [library root](src/lib.cdt) re-exports every public symbol. Scalar domain errors propagate as C∆ errors. Checked integer operations also propagate overflow errors. `factorial` accepts indices up to 20, `fibonacci` up to 92, and `gcd` accepts nonnegative integers. Primality uses trial division.

Real functions use floating-point approximations. Angles are in radians and trigonometric accuracy depends on range reduction, especially for large arguments. `exp` accepts inputs in `[-700, 700]`; functions built on it inherit that bound. The error function approximation has absolute error below approximately `2e-7` on ordinary finite inputs. The normal distribution uses those approximations and clips the far tails. Statistical inputs are finite and use borrowed slices.

```sh
cdt --check
cdt --release tests/smoke.cdt -o math-smoke
./math-smoke
```

The smoke program checks the API against reference values, full-width modular arithmetic, numerical tolerance, and typed domain failures.
