## Grapht Dependency Injector

This is the documentation & project planning wiki for Grapht, the dependency injector developed by [GroupLens Research](http://grouplens.org).


### Getting Started

To start using grapht, configure and build an `Injector`.

    import org.grouplens.grapht.Injector;
    import org.grouplens.grapht.InjectorBuilder;
    ...
    InjectorBuilder builder = new InjectorBuilder();
    builder.bind(MyInterface1.class).to(MyImpl1.class); // singleton
    builder.bind(MyInterface2.class).unshared().to(MyImpl2.class); // new instance per getInstance
    Injector injector = builder.build();

Then, you can use this injector to retrieve instances:

    injector.getInstance(MyInterface1.class);

Make sure that your injectables (like MyImpl1 and MyImpl2) have a default constructor, or that the constructor is annotated with `@Inject` and depends on injectable types.

### Documentation

- [Qualifier Matchers](QualifierMatchers)

### Development

- [Roadmap](Roadmap) for planning Grapht releases.


### Guides

- [Play 2 Integration](PlayIntegration)
