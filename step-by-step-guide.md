# Step by step guide to implementation

## Adding the Fhi.HelseId component to your Web Backend

### Add your own configuration class

Fhi.HelseId has a built-in abstract configuration class, which contains the required and default settings you need.  You need to create your own configuration class where you might add other settings if you need that.

For dependency injection of this class, it is wise to also add an interface for it.

``` csharp
 public interface IMyHelseIdkonfigurasjon : IHelseIdWebKonfigurasjon
    {

    }

  public class MyHelseIdkonfigurasjon : HelseIdWebKonfigurasjon,  IMyHelseIdkonfigurasjon
    {

    }   

```









``` csharp


```