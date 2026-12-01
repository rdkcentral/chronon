# chronon

`chronon` is a testable time package.

[![Build Status](https://github.com/rdkcentral/chronon/actions/workflows/ci.yml/badge.svg)](https://github.com/rdkcentral/chronon/actions/workflows/ci.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/rdkcentral/chronon)](https://goreportcard.com/report/github.com/rdkcentral/chronon)
[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/chronon/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/release/rdkcentral/chronon.svg)](https://github.com/rdkcentral/chronon/releases)
[![GoDoc](https://pkg.go.dev/badge/github.com/rdkcentral/chronon)](https://pkg.go.dev/github.com/rdkcentral/chronon)

> [!NOTE]
> This repository moved from [xmidt-org/chronon](https://github.com/xmidt-org/chronon).
> The Go module path is now `github.com/rdkcentral/chronon`. To migrate, change
> imports of `github.com/xmidt-org/chronon` to `github.com/rdkcentral/chronon`.

## Table of Contents

- [Overview](#overview)
- [Code of Conduct](#code-of-conduct)
- [Install](#install)
- [Contributing](#contributing)

## Overview

`chronon` aims to make concurrent, time-related `golang` code easier to test.  In particular, `chronon` avoids having package-level state or a "test mode" that unit tests use to drive timers, tickers, etc.

## Code of Conduct

This project and everyone participating in it are governed by the [XMiDT Code Of Conduct](https://xmidt.io/docs/community/code_of_conduct/). 
By participating, you agree to this Code.

## Install

```
go get -u github.com/rdkcentral/chronon
```

## Contributing

Refer to [CONTRIBUTING.md](CONTRIBUTING.md).
