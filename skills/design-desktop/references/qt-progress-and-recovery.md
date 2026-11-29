# Qt Widgets progress and recovery

Use this reference for slow operations, device initialization, or interruption
and recovery flows in a desktop app using PySide6 or Qt Widgets.

- Prefer feedback near the affected controls when the rest of the window remains
  useful. Consider a dialog when the user must respond or unrelated interaction
  would interfere with the operation. Reuse the app's existing pattern when it
  serves that purpose.
- Name the operation and use measured progress where it exists. For unknown
  duration, use a busy indicator such as `QProgressBar` with a range of 0 to 0
  and a text status that tells the user what is happening.
- Offer Cancel only when the operation can stop safely. Connect the action to the
  existing cancellation path. `QProgressDialog.canceled` is a signal from the
  UI, so verify what the worker does after receiving it and when the operation
  is safe to start again.
- If an operation fails, explain what happened, the effect on existing data
  when known, and what the user can do next. Keep retry or reconnect actions
  available where the app supports them. For a modal prompt, check initial focus,
  keyboard dismissal, and focus after close. Use platform button roles when they
  fit the interface.

Verify a successful run and the most relevant interruption with safe inputs.
Check that the interface stays responsive, that status changes reflect the
actual operation, and that a late result cannot overwrite the recovery state.
Separate simulated device errors from verification with physical hardware.

Qt references: [QProgressBar](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QProgressBar.html),
[QProgressDialog](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QProgressDialog.html),
and [QDialogButtonBox](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QDialogButtonBox.html).
