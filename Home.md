Welcome to the YtFlowApp wiki!

# How to use

See [Quick Start](https://github.com/YtFlow/YtFlowApp/wiki/Quick-Start). Also see [Configuration Guide](https://github.com/YtFlow/YtFlowApp/wiki/Configuration-Guide) on how to set up an advanced proxy client.

# YtFlow (Legacy) and YtFlowApp (next)

YtFlow (Legacy) refers to the app written in C#, composed of [YtFlowTunnel (C#)](https://github.com/YtFlow/YtFlowTunnel), [YtCrypto (C++)](https://github.com/YtFlow/YtCrypto) and [Wintun2socks (C++)](https://github.com/YtFlow/Wintun2socks). Although it has proven the possibility to run Shadowsocks on Windows Phone successfully, there are a few problems left such as bad performance and unstable connection management. Besides, the fast-evolving .NET ecosystem is the biggest blocker in that our target framework, .NET Standard 1.6, has been abandoned. This means we cannot take advantage of most actively maintained NuGet packages and [more than a half of .NET APIs][1]. More frustratingly, the .NET Native toolchain is broken and unmaintained.

Thus, we decided to move away from .NET. The UWP app itself will be using C++/WinRT, while the VPN implementation [YtFlowCore](https://github.com/YtFlow/YtFlowCore) will be a pure-Rust library. As a result, we are able to adopt almost everything in the native world, such as OpenSSL, SQLite or Tokio, with ease. The overall performance is improved automagically without profiling and fine tuning as well.

We encourage everyone to try out the brand new version by [joining in the YtFlow Beta testing program][2]. As YtFlowApp (next) is in heavy development, some features in YtFlow (Legacy) like subscription management etc. are still missing. You are welcome to subscribe [YtFlow β](https://t.me/YtFlowChannel) for latest development progress.

[1]: https://docs.microsoft.com/en-us/dotnet/standard/net-standard?tabs=net-standard-1-6
[2]: https://forms.office.com/Pages/ResponsePage.aspx?id=DQSIkWdsW0yxEjajBLZtrQAAAAAAAAAAAAZAAJskVm9UMThNRlZRR1E5Q1dBMjM1MjFXVEk0UDlTMS4u
