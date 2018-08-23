The following list is the help section detailing the arguments available in the latest version of codecov.

```
codecov 1.0.5
Copyright (c) 2017-Present Larz White, Kim J. Nordmo

  --branch             Specify the branch name.

  -b, --build          Specify the build number.

  -c, --sha            Specify the commit sha.

  --disable-network    Toggle functionalities. (1) --disable-network.
                       Disable uploading the file network.

  -d, --dump           Don't upload and dump to stdin.

  -e, --env            Specify enviornment variables to be included with this 
                       build. (1) CODECOV_ENV=VAR1,VAR2. (2) -e VAR1 VAR2.

  -f, --file           Target file(s) to upload. (1) -f 'path/to/file'. Only 
                       upload this file. (2) -f 'path/to/file1 path/to/file2'. 
                       Only upload these files.

  --flag               Flag the upload to group coverage metrics. (1) --flag 
                       unittests. This upload is only unittests. (2) --flag 
                       integration. This upload is only integration tests. (3) 
                       --flag ut,chrome. This upload is chrome - UI tests.

  -n, --name           Custom defined name of the upload. Visible in Codecov 
                       UI.

  --no-color           Remove color from the output.

  --pr                 Specify the pull request number.

  --root               Used when not in git/hg project to identify project root
                       directory.

  --required           Exit with 1 if not successful. Default will Exit with 0.

  -r, --slug           owner/repo slug used instead of the private repo token 
                       in Enterprise. (option) Set environment variable 
                       CODECOV_SLUG=:owner/:repo.

  --tag                Specify the git tag.

  -t, --token          Set the private repository token. (option) set the 
                       enviornment variable CODECOV_TOKEN=:uuid. (1) -t uuid.

  -u, --url            Set the target url for Enterprise customers. (option) 
                       Set environment variable 
                       CODECOV_URL=https://my-hosted-codecov.com.

  -v, --verbose        Verbose mode.

  --help               Display this help screen.

  --version            Display version information.
```