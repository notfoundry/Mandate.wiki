Mandate provides built-in support for a number of command-executable method parameter types, providing a reasonably expansive set of functionality to work with when designing commands.

# Numbers

All default Java implementations of the [Number](https://docs.oracle.com/javase/8/docs/api/java/lang/Number.html) interface are supported, including Byte, Short, Integer, Long, Float, Double, BigInteger, and BigDecimal. The primitive number types corresponding to those wrapper classes are also fully supported. A command defined like this is fully supported:

```java
    @Executes
    @Syntax(root = {"acceptNumbers"})
    public void acceptNumbers(Byte b, short s, Integer i, long j, Float f, double d, BigInteger bi, BigDecimal bd) {
        ...
    }
```

The default number argument handler also supports imposing limits on the kinds of numbers that are valid for any given parameter through the use of the **@IntClamp** and **@RealClamp** annotations, applicable to integral and real number types respectively. Both annotations have two members, _min_ and _max_, that define the upper and lower bounds for any given number. By default, _min_ is the smallest supported number for the given parameter type and _max_ is the largest supported number for that type. An example of their uses might be:

```java
    @Syntax(root = {"account", "acc"})
    @Executes(tree = {"balance|bal", "increment|add"})
    public void incrementAccountBalance(@IntClamp(min=0) long accountId, @RealClamp(min=0.0) BigDecimal amount) {
        ...
    }
```

A declaration like this would guarantee that the provided account ID will not be less than zero, and that the amount by which the account balance will be incremented will also not be less than zero.

# CharSequences

All default Java implementations of the [CharSequence](https://docs.oracle.com/javase/8/docs/api/java/lang/CharSequence.html) interface are supported, including CharBuffer, Segment, String, StringBuffer, and StringBuilder. A command defined like this is fully supported:

```java
    @Executes
    @Syntax(root = {"acceptChars"})
    public void acceptChars(CharBuffer chars, Segment seg, String str, StringBuffer buf, StringBuilder sb) {
        ...
    }
```

Similar to how limits on numbers can be imposed, there are certain restrictions that can be applied to CharSequence arguments during argument processing. This can be done by using the **@Equals** and **@Length** annotations, which serve to limit the kinds of strings that are supported.
* **@Equals** serves as a string equality tester. The annotation has two members, _value_ and _regex_, that define what string patterns are valid for the annotation parameter and whether or not those patterns should be compiled to regular expressions prior to checking if any user arguments match it, respectively. By default, _regex_ is set to _false_.
* **@Length** is a general-purpose annotation that, when applied to a CharSequence parameter, limits what the minimum and maximum string length for any arguments passed to it are. The annotation has two members, _min_ and _max_, that define the minimum and maximum number of characters that can exist in a given CharSequence. By default, _min_ is _0_ and _max_ is the maximum supported length of an array of characters.

An example of their uses might be:

```java
    @Executes
    @Syntax(root = {"connect"})
    public void connectToServer(
            @Equals(value={"^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$"}, regex=true) String ipAddress,
            @IntClamp(min=0, max=65535) int port) {
        ...
    }
```

Though the example is admittedly contrived and forgoes the possibility of having a custom error message if the input string does not match the supplied regex, this command will ensure than only valid IPv4 addresses and valid ports can be provided as arguments. It might be more practical to use a custom argument handler supplying InetAddress instances for a practical implementation of this.

# Enumerations

Any Enumeration can be used as a parameter type in a command. This can be used to limit the number of possible values of an argument without having to resort to using an equality-bounded CharSequence argument. An example of its use might be:

```java
    @Executes
    @Syntax(root = {"matchdays"})
    public void listMatchingDaysInMonth(Month month, DayOfWeek day) {
        ...
    }
```
In this example, the possible values of _month_ are limited to valid English month names, and the possible values of _day_ are limited to valid English day names. Both Enum#name and Enum#toString are considered as valid names to match against when parsing user input.

# Arrays

TODO

# Lists

TODO

# Maps

TODO

# Sets

TODO

# Collections