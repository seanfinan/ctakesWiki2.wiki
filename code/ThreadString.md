## `final class ThreadString implements CharSequence`

A representation of text that can check its container thread for interruptions. This allows a break within tight charAt(..) calling loops, which can otherwise become infinite in a corrupt find.