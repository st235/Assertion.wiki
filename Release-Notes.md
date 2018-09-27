## Version 0.0.3

Implemented _environment_ support. Now must configure the assertions in the application.
We add interface to control working mode and ability to fall the execution process. 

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
