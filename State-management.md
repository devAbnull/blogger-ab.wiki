Try using `Undux`(https://undux.org/) for all state management.
This is an alternative to `redux`, but the underlying theory is the same just it removes `actions` and `reducers` part of redux, instead one could directly get and set state value. And provides side effects handling by subscribing to store just like RxJS. 

__Points of concern__
Any Component connected to is re-rendered, can use `Container` and `Preview` component approach where `Container` component only reads/writes in `store`. But this would end up like redux writing `mapStateToProps` and `mapDispatchToProps`. But yes, no need for reducer or action.