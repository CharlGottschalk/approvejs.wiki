##### [Upgrading to 1.0.0 from <= 0.0.6](#upgrading-to-100-from--006)

---

## Upgrading To 1.0.0 From <= 0.0.6

#### Strength Test

The only major changes made is to the [strength](Built-In-Tests#strength) test. The resulting properties after running this test has been renamed to make more sense and moved from the nested `.score` object to the root of the result.

Consider the following code:

```javascript
var rule = {
    strength: {
        min: 8,
        bonus: 10
    }
};
var result = approve.value('some text', rule);
```

###### The result (< v1.0.0) would look like the following:

```javascript
{
    approved: false,
    errors: [],
    message: 'Weak',
    minimum: 8,
    minimumBonus: 10,
    score: {
        value: 1,
        isMinimum: true,
        hasLower: true,
        hasUpper: false,
        hasNumber: false,
        hasSpecial: false,
        isBonus: false,
        strength: 0
    }
}
```

###### From v1.0.0 the result will now be:

```javascript
{
    approved: false,
    errors: [],
    strength: 'Weak',
    points: 1,
    isMinimum: true,
    hasLower: true,
    hasUpper: false,
    hasNumber: false,
    hasSpecial: false,
    isBonus: false,
    percent: 0
}
```

1. `result.message` is now `result.strength`
2. `result.score.value` is now `result.points`
3. `result.score.isMinimum` is now `result.isMinimum`
4. `result.score.hasLower` is now `result.hasLower`
5. `result.score.hasUpper` is now `result.hasUpper`
6. `result.score.hasNumber` is now `result.hasNumber`
7. `result.score.hasSpecial` is now `result.hasSpecial`
8. `result.score.isBonus` is now `result.isBonus`
9. `result.score.strength` is now `result.percent`

#### Versioning

I initially used a custom versioning system, but to avoid confusion and follow the standard, ApproveJs will now follow proper semantic versioning ([semver](http://semver.org/)).