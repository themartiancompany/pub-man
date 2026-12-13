..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)

=====
pub
=====

-----------------------
Ur publishing tool
-----------------------
:Version: pub |version|
:Manual section: 1

Synopsis
========

:command:`pub` *[options]* *package*

Description
===========

*pub* is the reference utility to publish packages on the Ur,
the decentralized, distributed, uncensorable, undeletable
user repository and application store of Life and DogeOS.


Options
============

-W repo-dir

  Repo directory.


-S origin

  Repo origin.


-D publishing-platform

  Publishing platform.
  It can be 'ur', 'gur', 'fur'.


-P target-publisher

  Target publisher.
  It's 'themartiancompany' for
  gur' and 'fur' and user's
  wallet address for 'ur'.


-R <y/n>

  If set to 'y', it will skip
  recipe publishing.


-U target-uri

  To manually specify the signed
  package recipe archive evmfs URI
  and skip upload.


-L <y/n>

  Whether to list package
  for user search. Requires to
  be a registered Ur publisher.


-O computing-platform

  Life or DogeOS base platform for
  which the binary package is built
  ('arch', 'termux').


Signing options
===================

-H gnupg-home

  GNUPG home directory.


-K fingerprint

  OpenPGP signature key.


-E email-like-id

  OpenPGP signature email.


Selling options
===================

-M target-price

  Target price for the package.


-m measure-unit

  Measure unit for the network
  currency. It can be 'ether'
  and 'wei'.


-g price-currency

  Address of the \*RC-20 token
  the application is being sold
  for. Defaults to network gas,
  so dollars for the default
  network.


Contract options
=================

-A ur-address

  Address of the *User Repository*
  contract on the network.


-B up-address

  Address of the *User Repository
  Publishers* contract on the
  network.


-C pp-address

  Address of the *Package Publishers*
  contract on the network.


-V ur-version

  Version of the target
  *User Repository* contract.


LibEVM options
===============

-u

  Whether to retrieve file system
  address from user directory or custom
  deployment.


-d deployments-dir

  Contracts deployments directory.


-n network

  EVM network name, chain ID or
  RPC URL.


Credentials options
====================

-N wallet-name

  Wallet name.


-w wallet-path

  Wallet path.


-p wallet-password

  Wallet password path.


-s wallet-seed

  Wallet seed path.


-k api-key

  Etherscan-like service key.


Application options
=====================

-h

  Display help.


-c

  Enable color output.


-v

  Enable verbose output.


Environment variables
=====================

EVMFS_OPTS: options to pass to evmfs when uploading the recipe.


Bugs
====

https://github.com/themartiancompany/pub/-/issues


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.


See also
========

:man:`ur`

  Reference implementation of the Ur,
  the decentralized, distributed, uncensorable, undeletable,
  permissionless user repository and application store
  of Life and DogeOS.


:man:`aspe`

  Ur reference downloader client.


:man:`evmfs`

  Ethereum Virtual Machine File System reference client,
  used by the 'pub' to write recipes undeletably.


:man:`evm-gpg`

  OpenPGP on Ethereum specification reference client,
  used by the 'pub' to sign the recipes.


:man:`evm-contract-call`

  EVM Toolchain contract caller, used to interact
  with the programs.


.. include:: variables.rst
