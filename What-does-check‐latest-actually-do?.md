This action parses the content of the swift.org site for latest toolchains, which allows no manual interference to add support for newly published toolchains as long as there is no breaking change.

The limitation with having only this approach is as soon as a braking change introduced in swift.org toolchain format this action would have broken. Hence this action keeps a specific snapshot of swift.org website that is tested exhaustively with the CI of this action and used for parsing toolchains data. This snapshot is also updated daily after passing all the requirements. One example is [#237](https://github.com/SwiftyLab/setup-swift/pull/237), since some of the tests are failing the merging was blocked.

`check-latest` flag allows you to circumvent this by taking the latest snapshot instead of using the pre-saved snapshot. For example, if the swift.org snapshot this action uses has Swift 5.9.2 as the stable toolchain, and latest toolchain available in swift.org is Swift 5.10, with `check-latest` enabled the latest published Swift 5.10 in swift.org can be installed by this action.

> [!CAUTION]
> Enabling `check-latest` comes at a cost of breaking actions if there is a breaking change in swift.org.