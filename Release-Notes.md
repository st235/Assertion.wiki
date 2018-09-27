## Version 0.0.3

Implemented _environment_ support. You may configure the assertions in the application now.
We add interface (`AssertionEnvironment`) to control working mode and ability to fall the execution process. 

You must implement this interface and set it to `Assert` class as a static dependency, for example, like below:

```java

    private static class DefaultEnvironment extends AssertionEnvironment {
        @Override
        public boolean isEnabled() {
            return BuildConfig.DEBUG;
        }

        @Override
        public void fall(@NonNull String message) {
            // optional, by default throws an exсeption
        } 
    }

    @Override
    public void onCreate() {
        Assert.setEnvironment(new DefaultEnvironment());
    }

```
