Profiles are used to divide the application in various parts that can be activated and deactivated.

The `@Profile` attribute can be added to controllers, components and entities, indicating that they will be active only when the profile is.

An active profile can be indicated in a `properties` file or using by implementing the `ProfilesConfiguration` interface in a class marked with `@Configuration`.