###VPN config file ###

`client `

`tls-client`

`# list of openvpn servers `
`remote openvpn2.lnf.infn.it 1194 `
`remote openvpn3.lnf.infn.it 1194 `
`remote openvpn4.lnf.infn.it 1194 `

`# use randomly the servers listed`
`remote-random`

`# connection timeout for server pool`
`server-poll-timeout 5`

`# use udp protocol`
`proto udp `

`# type of device to install  `
`dev tun `

`# `
`resolv-retry infinite `
`mute-replay-warnings `
`verb 3`

`# verify the server certificate`
`remote-cert-tls server `

`# Interval to renegotiate data channel key`
`# (set to infinite to take server settings)`
`reneg-sec 0`

`# verify certificate x509 name`
`verify-x509-name openvpn.lnf.infn.it name`

`# cipher used`
`cipher AES-256-GCM`

`# Hmac cipher`
`auth SHA256`

`# Password no cache in RAM`
`auth-nocache`

`nobind `

`# use username password authentication`
`auth-user-pass`

`# client send a disconnection to server`
`explicit-exit-notify 2`

`# certificates and keys `
`<ca>`
`-----BEGIN CERTIFICATE-----`
`MIIFoDCCA4igAwIBAgIJAMiNbnY1mTJYMA0GCSqGSIb3DQEBCwUAMD4xDTALBgNV`
`BAoTBElORk4xETAPBgNVBAcTCEZyYXNjYXRpMQ0wCwYDVQQIEwRSb21lMQswCQYD`
`VQQGEwJJVDAeFw0xOTEyMjAxODIzNTlaFw00OTEyMTIxODIzNTlaMD4xDTALBgNV`
`BAoTBElORk4xETAPBgNVBAcTCEZyYXNjYXRpMQ0wCwYDVQQIEwRSb21lMQswCQYD`
`VQQGEwJJVDCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBAKdQoiMpuq4h`
`7WNYShQPhqd2AGGTZ5MEKr2yRbf+sEKfay7lUCaY4hTJ5tmlj/a/w+/xGT6/zuhq`
`UUDu2NpxtAtffgmFOd9xhUbsfBf5hXfSGJ6N3z8PB0r7gvQq/2ZKi51dNmXdEENM`
`Ld5WtK/evF06V4RRnxgOjOAtPBs+hkEjgbf7MWgCmc2s8qwqGjuJQprwn3mrp+r2`
`PNNJM9EJBNI5A5WiMFYWeLKbiydPv6IXAt/Iry6wKtrCCXg9H0Z2zqZpEdOkzms6`
`p49fLjwfw3/we0PYk6fAVM2t+RSyhIQnVDRmKF+XIfay8j/ku2j5d5KhAkwZeCKY`
`EdlrAD3QL6fdqzZjNjDvGjWDbbfYN4x3HruULOMcMhunFIKz9fx3x21rU97mh73r`
`+vnyT2BKba1VwGcuQ7XjEMnoFm1LtvE+qMP0yCjb9r4Nm36RJDFCUuQvyerRHfuk`
`C6ER66SqbF8NAPBUjGckbI8gpdyHLSQ46AqclIzRCokTsf3ehgqvmi4AThk2PBd0`
`ng7UQY7Q9un7MHj2T5i+BpznmYehVHrqXLwhUz0bV+iA4OV+8pc6Fc1D48Nn67jg`
`stlguInFkVDVpZ9OpnuaiDuv0HGjOPuUu3Wew/MZiecRgWZBaQ5IE9hjQiVino3c`
`avqdyukOO8k4RCK07OECltpQmIyE0ioZAgMBAAGjgaAwgZ0wDAYDVR0TBAUwAwEB`
`/zAdBgNVHQ4EFgQU2vbNKHbZ2kEcUwL6s/NKmQamdocwbgYDVR0jBGcwZYAU2vbN`
`KHbZ2kEcUwL6s/NKmQamdoehQqRAMD4xDTALBgNVBAoTBElORk4xETAPBgNVBAcT`
`CEZyYXNjYXRpMQ0wCwYDVQQIEwRSb21lMQswCQYDVQQGEwJJVIIJAMiNbnY1mTJY`
`MA0GCSqGSIb3DQEBCwUAA4ICAQCKT5ahwlQOIx5mKq8ry0/NYuZ9aeyT+1/iC2me`
`2rxKRP76ePWy156Pi32/N17Ti6UJ+KL6ChneizuIbgZp0tJlmtHmVumH1jPQyVkG`
`wShhgyJa+9SN5FIgufpHdjeSQwXkK9+TZUVd3hycFjyN3Vq4GEsLMW/QdqNmjqGe`
`JW/X2Nk6k3gKZDTZhMT6NFiooMk21/KCDiNZM3uSfxx3k7QxoHE1xZpS4hgUt7K3`
`dlF9c2+OI19bIil5CAuQPu29D0EP9jQK2Xv3j2iNIessJm+jcGVm9uFaG+JNKFPj`
`LBXCSI9l6zb+DGCY7RScwEBq5MURN2PpHfFoNnBLT+x0M66GWrqfuWeFC4tczlhX`
`4GTpLCbf5KSq1LYYR3o4uPW6eS+FM/nUGPlZqXkzTfmThUGboBXhzOnGME0CD4kI`
`BVLTp6M/OBfqlANrib1T02jykHCBg+t31vfqT7WEHq56wyU9C4yxj6SmR8O4S2fR`
`4iK44kkJ0k2fmGgRnt2mIydQ1BcB8AGWx5bgnUAY4UF2aXy6QMYLaX8dH3r7uGu7`
`1LbL4RiLb8cZGLzfh6HPJhniebrp/fluU/uogsIVUxq+NchE9DCyY5A7xmS5koaa`
`ZeV035G3enI0+1T9K6JLiX90GH6OR5toQLU69U7oCLyzMff2CeZE+n4OYDX8TZDs`
`+iQmZQ==`
`-----END CERTIFICATE-----`
`</ca>`
`<tls-crypt>`
`-----BEGIN OpenVPN Static key V1-----`
`b780b037a6a30879d529bf1476fb388c`
`d9e0780306e0c3a68ba2a6b88d976fe0`
`7b92167567fa7da1bb22b1c145be9228`
`6e999dea6eadb6cb6dfa4f290df9f005`
`bf17770f7572680f0bc1e1d4e8decae5`
`77f850f98b897736eedd058d749b38ba`
`77cb3d5d044320147df3e9a03a3f8732`
`9fb6ca27af17b04ad78a2f65148cfada`
`577f2b6cc19a3ba65217081cbe1688ec`
`5e076e07bf4a010071ab4a6f7974887c`
`b1d6dd510db714c5c395996ab82b59da`
`72ccdcf33b332da03a3cf2abcd457183`
`f55a014606d6d20dd3cca3a8a16bef51`
`190b79edbca7acfee428746bf1ac3d65`
`09503dc879da5fa884f1c7a062abd138`
`15e5fed92559c1a1b51f0070ce0c3de1`
`-----END OpenVPN Static key V1-----`
`</tls-crypt>`
`<cert>`
`-----BEGIN CERTIFICATE-----`
`MIIGXTCCBEWgAwIBAgIJAPB4PuAkhm12MA0GCSqGSIb3DQEBCwUAMD4xDTALBgNV`
`BAoTBElORk4xETAPBgNVBAcTCEZyYXNjYXRpMQ0wCwYDVQQIEwRSb21lMQswCQYD`
`VQQGEwJJVDAeFw0yMDAxMDMxODAyNDRaFw00OTEyMjYxODAyNDRaMIGHMQswCQYD`
`VQQGEwJJVDENMAsGA1UECBMEUm9tZTERMA8GA1UEBxMIRnJhc2NhdGkxDTALBgNV`
`BAoTBElORk4xDDAKBgNVBAsTA0xORjERMA8GA1UEAxMIbG5mdXNlcnMxJjAkBgkq`
`hkiG9w0BCQEWF05ldC5TdXBwb3J0QGxuZi5pbmZuLml0MIICIjANBgkqhkiG9w0B`
`AQEFAAOCAg8AMIICCgKCAgEAu9LDty4iCRfRRg+aIPEJjmGugzOIV4TVxxDzBm3J`
`cnR2nEaZUhhCsQ2omP8WHjMQOcJDbXyA5g3UVdEbgEfy+F/kWDHjOqNOfSkWroJ/`
`ms3eHfVTBD2rWpjdcFTa0z9QNcI7Txa563CBcrcT3+SNbukyEzia2NvpQf4t437v`
`SMfLV0eSlMK8aoy8lorc3ignjgGSMDAvRl/aJsW/LTxggrzr0j1AlaysONKBGPND`
`SGQcXYISPsbf8/J37ndtiJafPaLSBRRHq/6zA8Qjy6ytM+5e6r/yUrg/3/4aMnfo`
`r6J932IMP7peIcoJ6IRpoAzk7gkePYFQ7FKnmQf5RO+TQ5y5uWddpkJMIuh/G4X6`
`OJl5mPsJJf0SdzfWrMni0QW03AlJYhC4/RhpyibsoTTlNqJMg/Ls7beRieE06dMt`
`WF9yCbctfcAdFE5r4x2hUypZoCxN/eATj9eluRubxBAFmL1sbwfWijjeIV/jF6sH`
`kM+wd4QeS3Tq4lLDMh+gKW7OagP62W+ulenH0fMI/5g7Vg7XzA8XIymtBbp1Sd1p`
`xWneZ8gRkXYmbSGJMM21MaamKidghFvAEEYyfFxyoZwjEkKRuLeHLB/s6ai0Vn78`
`YXYx5sX3dsSBuxORBHuGkg4I+LW6dgHo0ZBrinx4HtMQjIeotraBfMEvo5ryG51O`
`ngMCAwEAAaOCARIwggEOMAwGA1UdEwEB/wQCMAAwHQYDVR0OBBYEFMlqJqYomJ6g`
`aSc/3bNXRkx0EFXpMG4GA1UdIwRnMGWAFNr2zSh22dpBHFMC+rPzSpkGpnaHoUKk`
`QDA+MQ0wCwYDVQQKEwRJTkZOMREwDwYDVQQHEwhGcmFzY2F0aTENMAsGA1UECBME`
`Um9tZTELMAkGA1UEBhMCSVSCCQDIjW52NZkyWDA0BglghkgBhvhCAQ0EJxYlQ2xp`
`ZW50IENlcnRpZmljYXRlIGZvciBMTkYgT3BlblZQTiBDQTARBglghkgBhvhCAQEE`
`BAMCB4AwDgYDVR0PAQH/BAQDAgXgMBYGA1UdJQEB/wQMMAoGCCsGAQUFBwMCMA0G`
`CSqGSIb3DQEBCwUAA4ICAQBTto9OsVvXDjqatIpNc7JG65hyORxZ0swFpKgNpbt4`
`tIs3lnQD1qSrnt9obzCGuSynY4uI0Ve1ObYst6KFRg/vViYCFvTl1xKQAHpNVmot`
`Vs8BQDWsNXXZYItj/e/x07A8SMGUGvo3O3f4Vgys1h1bcrNkUeJxAQQVW8bmf8+y`
`or+nj+10/oL4RGnpSCs2ZsCBGTvbmv4/Vm5aPDcGQeOFlMfhGU9i/f3s+r8hW83e`
`4d7enaTNoaQWpoClCPlm/epQqo5bVr1bOICAUZk0q+UvqCUe70fpg+4FVCD/qWFC`
`1mHGeg8fGub7AkNQm7crCiKDUyo7E9SOW/cS+rg3Q4R1rQiTwHy/Vwip3BJGs2yi`
`5wvhYv3e7+MoAdgBIn5YK4ZgYYaw3WZWd1wJN3Z9Cie6aUXE51jsTyEaqlmppmlM`
`nEhOC+wBA+2gJBd20JKS8KYQwngnXb1IhsYy7d35ar9/J8J8F3VmLv6x5wwtP0qS`
`ky7QfqWcYry7FUUcuGdO3Gwx4ozjEe23iBwKxaO6j0/ME07S+TDdb+OYhK72odjr`
`719WLcJdvH6swSuo6xWrpzfFfEwj6bg2vj4OoPHp5TVXXqLFzIY/pEliGbQ9TNBy`
`82wBm+BGNcFuS1+P7n7WwH96SOf88tt1dBXcQ9Z0+f88kZPDNLUiEnH7WucWD2ip`
`WQ==`
`-----END CERTIFICATE-----`
`</cert>`
`<key>`
`-----BEGIN RSA PRIVATE KEY-----`
`MIIJKQIBAAKCAgEAu9LDty4iCRfRRg+aIPEJjmGugzOIV4TVxxDzBm3JcnR2nEaZ`
`UhhCsQ2omP8WHjMQOcJDbXyA5g3UVdEbgEfy+F/kWDHjOqNOfSkWroJ/ms3eHfVT`
`BD2rWpjdcFTa0z9QNcI7Txa563CBcrcT3+SNbukyEzia2NvpQf4t437vSMfLV0eS`
`lMK8aoy8lorc3ignjgGSMDAvRl/aJsW/LTxggrzr0j1AlaysONKBGPNDSGQcXYIS`
`Psbf8/J37ndtiJafPaLSBRRHq/6zA8Qjy6ytM+5e6r/yUrg/3/4aMnfor6J932IM`
`P7peIcoJ6IRpoAzk7gkePYFQ7FKnmQf5RO+TQ5y5uWddpkJMIuh/G4X6OJl5mPsJ`
`Jf0SdzfWrMni0QW03AlJYhC4/RhpyibsoTTlNqJMg/Ls7beRieE06dMtWF9yCbct`
`fcAdFE5r4x2hUypZoCxN/eATj9eluRubxBAFmL1sbwfWijjeIV/jF6sHkM+wd4Qe`
`S3Tq4lLDMh+gKW7OagP62W+ulenH0fMI/5g7Vg7XzA8XIymtBbp1Sd1pxWneZ8gR`
`kXYmbSGJMM21MaamKidghFvAEEYyfFxyoZwjEkKRuLeHLB/s6ai0Vn78YXYx5sX3`
`dsSBuxORBHuGkg4I+LW6dgHo0ZBrinx4HtMQjIeotraBfMEvo5ryG51OngMCAwEA`
`AQKCAgApjMyjH1+EJ3KyTw1HsEru5okWmTXWNpqcORGqIGtqGH2MwMl2Mcu/I0hi`
`4DtiXuV+AY2tENfrDLAmc+XjkQcdDwmSwSaFeE8KvSY5YMEd2+EBO54r2ACqQBrs`
`mLj39o+l9Nvt+RcUEIVyfTG2W/c1y/y559HJm4yUfshkBVamARzop/qzUgkggRXP`
`L9UAiF2Huq0+X8p1hQrbfO938F1hTq3UipxZACPxRhAtFtORliP4Q6gJnzE35DHH`
`3T+r8bY0impvmTbpw6SSdrd8fSyrylXRFLlkt0HaKXpeI8yj3gx+eFBBYNcmHm3m`
`tDQxpeiXCAlajdr7DKXq4qqwJ1eqQlmNUORZ9S79xT0XW64NBkDbHgBbnsIoG/Ps`
`Trne2dhamkA2FDXM9cJ0EHBCCwHkoH1KRamlz8pmJ1aMY+bGa9h0OADrEXgJ5Uc2`
`rD11L9FTtTbsJkD0P9o2KGxtRaF9pp+jnGVSHsCGbTU+BvAqUgotaSZQs8aWVTIG`
`uU7CnnymmyHGph1xCQRNXnKyVnXUodo5ohTSuqoGdbDef9fP11duPpkLJYLPMnQ0`
`+kvVBxrKPDJz4SdI2L3qt9gHvp5bwiIkCv4Tk7+Z5UMdlpTXgqUen8Sw+Op782XM`
`QHY7sQT9otf4mix3A3w9zy9xKGHlGksMMg4e+zcNJwKupRVYgQKCAQEA4WEMGNZb`
`ZDhm+Y2DAB+4+drGwc64WphBDIgUytONCINd2sPZgDywuM0bQALI5qbmYt36PEzW`
`IHw5okHQ02N8aNfPmpzHUplEfT4buZiui75CM3RwxrlQ5qlcDA6veIG3ei26iheQ`
`/J14i7PxelVfnCaTfmKOv9iIbjf9JelVW2T6I1hPUX88ca51YxyiPVIab8SdsFIO`
`NzwCqOKAM3omRDv+VZFfLtDRvdzAFGJDGjswX2gy8sveLey8PNnX8y+PtDU83skj`
`KrEXpGypMRNuW+oAhdyG8BhLqGhgUAbO0yvOF57YBqINHPId8JZjiUZVt97NWPpF`
`ivS2OG7pheJyIQKCAQEA1Vd7bw9Gvmr7LcojXmGsOKSx0wkHaai94jQ1a4t6Br4T`
`Kns3MNGZZ1s/SkjnrkRAvNZr/xf2FgCepns+G4aT+twx1vlnPoau/Gud3qVYxnf9`
`Vw9G3yIxFWM8jz2XXPL1fwvPygu0VYbhcaAQwC2q0sQinOMmyui2bCXai4EmjNal`
`zsI4nMDK5L2JAsRoxt3gnqLRNAfHKBt1bKC74Nh+6055lfhFzFUQlAfYnMZjoyD3`
`d9zpe/feU5+1NxqB/nKRRhutX7cIU0roALsJaWm1EBlU4JbzZ0wkw6nCiVKynBMd`
`1h/vc4GCzQv+nsnjRKaOCXSv9WnQqw1mRIhkobeTowKCAQEAu1O2gk5o1/wpWvLM`
`F6ZGUSYOXbg8ctBqAMh6v7rmVlUaBWMTvQq0uGWCaMnnwg6nHzXxb31N3OJj5QFf`
`WNQv69S0sYXuBjFuQ8sDsFe/fFc/HxWBRytwmsfZwgvSvQ7UObEYgv7je5RHRZbi`
`9xNOzLMjlMDGdZ68hx/yQTiXwcdEQWx9QPfIfZTL7P03vFApuQxrJMqPFknCzCy2`
`8hJtC/nxg524x2i5bF23KTojHAJmSmaJMlVQ7kr+inVmkLLPdrFpTqNPn4RiakAG`
`wMutxqfQl3KclaMb/3YB14JRFiQqwGc+lwTKcWyshfP593eGd7WwaGxcsQqFCpLl`
`dmqpAQKCAQEAhaOoSZibKxrevv85ipzKgi0Ay36Dazdtwu4LbJPRW7njTaAjoWwa`
`mTj6e3ER2AMfPmte+UusNnoq54SaEioKNoGKouxWNT+vC6XqHZcb9i8hvlBuh8Xm`
`U0x3mg7t6yayi+P9RMZyL4UvYbrv40J4GFEOkZJlMYP3CeXocaz0VhL7iHn3dpH6`
`RrFHyzj3nWNNmnHJdLtOkRwqQWKqbh2P25yr4zrDlkzO9ru3f/VyYrR68FWs2KAb`
`X+zSWnM7bQWdZPpfb267Q1nP3O1M5wB1kGEd3xYP4Ow8t2h22Qi5o7UB4qjcmVFO`
`e12BITy8Jbvji57RvnyLXyskndeGmhrh2wKCAQA29ZIYovtFjV+WoQ7gbNEl91AF`
`4A7RFFPmdPxIl3u/fj8iSKPy3zvZTl2pGNEDkwgNlmGO746uioKBwKWJuv8GGbGH`
`AQXmiyGqIAe6DGLjgFYFVWx38+1BBG2ZQ1lj8oZVl8jDJz6TuTemM2JcVzSmgrfa`
`+j5XBT2j9AoNFCV4GMiRzBSvW46Up3pW/t3lSGS2iJnwicToMeGvuzIT7f1LfXOG`
`T6PbSyEB4XWNoMLP/ALyiH2v8NLxRNyFRuxGRjX1m+53RXSRwTdLgdADYv4WCN2X`
`h5TK1uT4OU95fajj9mW84dOwXUxa7Wq5SeVXEzF02uyz5PsQ0e4pL1Bg5TSr`
`-----END RSA PRIVATE KEY-----`
`</key>`