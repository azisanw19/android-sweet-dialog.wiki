# Documentation android-sweet-dialog

## Dialog Confirmation

```kotlin
val dialog = DialogConfirmation(this)
dialog.setTitle("Logout Account")
    .setImageDrawable(ContextCompat.getDrawable(this, android.R.drawable.ic_menu_manage))
    .setDescribe("Lorem ipsum")
    .setOnNegativeClickListener {
        // TODO(on set negative click)
    }
    .setOnPositiveClickListener {
        // TODO(on set positive click)
    }

// for show dialog
dialog.show()

// for dismiss dialog
dialog.dismiss()
```

## Dialog Error

```kotlin
            val dialog = DialogError(this)

            dialog.setTitle("this is title")
                .setDescribe("This is describe")
                .setOnNegativeClickListener {
                    Toast.makeText(this, "Error negative click", Toast.LENGTH_LONG).show()
                }
                .show()
```

## Dialog Success

```kotlin
            val dialog = DialogSuccess(this)

            dialog.setTitle("this is title")
                .setDescribe("This is describe")
                .setOnNegativeClickListener {
                    Toast.makeText(this, "Error negative click", Toast.LENGTH_LONG).show()
                }
                .show()
```

## Dialog Warning

```kotlin
            val dialog = DialogWarning(this)
                .setTitle("Logout Account")
                .setImageDrawable(ContextCompat.getDrawable(this, android.R.drawable.ic_menu_manage))
                .setDescribe("Lorem ipsum")
                .show()
```

## Dialog Loading

```kotlin
            val dialog = DialogLoading(this)
                .setVisibleNegativeButton(true)
                .show()
```