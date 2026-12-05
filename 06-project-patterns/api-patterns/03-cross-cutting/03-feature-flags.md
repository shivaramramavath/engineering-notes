# Feature Flags

- Inject a `FeatureFlags` interface (`isEnabled(flagKey, context)`), keep evaluation at **1 decision point**, and remove temporary release flags once 100% rolled out.
