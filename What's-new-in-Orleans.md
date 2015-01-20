## Orleans Open Source v1.0 Update (January 2015)
Since the September 2014 Preview Update we have made a small number of public API changes, mainly related to clean up and more consistent naming. Those changes are summarized below:

## Public Type Names

Old API   | New API
------------- | -------------
OrleansLogger | Logger
OrleansClient | GrainClient 
Grain.ActivateAsync | Grain.OnActivateAsync
Grain.DeactivateAsync | Grain.OnDeactivateAsync
Orleans.Host.OrleansSiloHost | Orleans.Runtime.Host.SiloHost 
Orleans.Providers.IOrleansProvider | Orleans.Providers.IProvider
Orleans.Runtime.ActorRuntimeException | Orleans.Runtime.RuntimeException
OrleansConfiguration | ClusterConfiguration
LoadAwarePlacementAttribute | ActivationCountBasedPlacementAttribute

## Other Changes

All grain placement attribute (including [StatelessWorker]) now need to be defined on grain implementation class, rather than on grain interface.


## September 2014 Preview Update

September 2014 Preview Update are described [here] (https://orleans.codeplex.com/wikipage?title=What%27s%20new%20in%20Orleans%3f&referringTitle=Orleans%20Documentation).

