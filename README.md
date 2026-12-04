# boost-release

`boost_1_93_0_rc1.tar.gz`, split into three parts because GitHub rejects files over 100 MB.

Join and verify (Linux/macOS):

    cat boost_1_93_0_rc1.tar.gz.part* > boost_1_93_0_rc1.tar.gz
    sha256sum -c boost_1_93_0_rc1.tar.gz.sha256

Windows (cmd):

    copy /b boost_1_93_0_rc1.tar.gz.part0+boost_1_93_0_rc1.tar.gz.part1+boost_1_93_0_rc1.tar.gz.part2 boost_1_93_0_rc1.tar.gz
