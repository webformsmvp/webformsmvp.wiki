The Web Forms MVP library has full support for IoC (Inversion of Control) containers.

## Pre-built Integrations

<table>
  <thead>
    <tr>
      <th>Container</th>
      <th>Factory Type</th>
      <th>NuGet Package</th>
    </tr>
  </thead>
  <tr>
    <td><a href="http://code.google.com/p/autofac/">Autofac</a></td>
    <td>WebFormsMvp.Autofac.AutofacPresenterFactory</td>
    <td><a href="http://nuget.org/List/Packages/WebFormsMvp.Autofac">WebFormsMvp.Autofac</a> (official)</td>
  </tr>
  <tr>
    <td><a href="http://castleproject.org/">Castle</a></td>
    <td>WebFormsMvp.Castle.MvpPresenterKernel</td>
    <td><a href="http://nuget.org/List/Packages/WebFormsMvp.Castle">WebFormsMvp.Castle</a> (official)</td>
  </tr>
  <tr>
    <td><a href="http://castleproject.org/">Unity</a></td>
    <td>WebFormsMvp.Unity.UnityPresenterFactory</td>
    <td><a href="http://nuget.org/List/Packages/WebFormsMvp.Unity">WebFormsMvp.Unity</a> (official)</td>
  </tr>
  <tr>
    <td><a href="http://ninject.org/">Ninject</a></td>
    <td>WebFormsMvp.Contrib.Ninject.MvpPresenterKernel</td>
    <td>WebFormsMvp.Contrib.Ninject.dll from <a href="http://webformsmvpcontrib.codeplex.com/">contrib</a></td>
  </tr>
  <tr>
    <td><a href="http://structuremap.github.com/structuremap/">StructureMap</a></td>
    <td>WebFormsMvp.Contrib.StructureMap.StructureMapPresenterFactory</td>
    <td>WebFormsMvp.Contrib.StructureMap.dll from <a href="http://webformsmvpcontrib.codeplex.com/">contrib</a></td>
  </tr>
</table>

## Consuming your IoC container

To use IoC with your presenters, add more arguments to your presenter's constructor. For example:

    public class NewsTickerPresenter : Presenter<IView<NewsTickerModel>>
    {
        readonly INewsRepository repository;
    
        public NewsTickerPresenter(IView<NewsTickerModel> view, INewsRepository repository)
            : base(view)
        {
            this.repository = repository;
    
            View.Load += ...;
        }
    }

In this scenario, the `IView<NewsTickerModel>` argument would be supplied by the Web Forms MVP framework as per usual but the `INewsRepository` argument would be supplied by the IoC container.

## Integrating your IoC container

The presenter binder exposes a static property where you can supply your own presenter factory. This is a natural place to integrate your IoC container. The best time to set it is in the `Application_Start` event handler.

    public class Global : HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            PresenterBinder.Factory = new MyPresenterFactory();
        }
    }
