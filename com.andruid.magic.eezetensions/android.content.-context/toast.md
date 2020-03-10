[library](../../index.md) / [com.andruid.magic.eezetensions](../index.md) / [android.content.Context](index.md) / [toast](./toast.md)

# toast

`fun `[`Context`](https://developer.android.com/reference/android/content/Context.html)`.toast(msg: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, duration: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Toast.LENGTH_SHORT, fromBg: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Extension function to show toast from background threads

### Parameters

`msg` - toast message

`duration` - toast duration (default = [Toast.LENGTH_SHORT](https://developer.android.com/reference/android/widget/Toast.html#LENGTH_SHORT)

`fromBg` - toast from background (default = false)

**Receiver**
context of the calling component

`fun `[`Context`](https://developer.android.com/reference/android/content/Context.html)`.toast(@StringRes msgRes: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, duration: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Toast.LENGTH_SHORT, fromBg: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Extension function to show toast from background threads

### Parameters

`msgRes` - string resource for toast message

`duration` - toast duration (default = [Toast.LENGTH_SHORT](https://developer.android.com/reference/android/widget/Toast.html#LENGTH_SHORT)

`fromBg` - toast from background (default = false)

**Receiver**
context of the calling component

