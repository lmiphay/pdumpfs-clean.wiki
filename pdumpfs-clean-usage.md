## Usage Notes

    $ /usr/bin/pdumpfs-clean --help
    Usage: pdumpfs-clean [OPTIONS] directories...
    OPTIONS:
    --help,              -h: show this help
    --keep KEEPARGS,     -k: use KEEPARGS to decide delete directories
    --no-act,            -n: run command but don't do it
    --verbose,           -v: verbose output
    --force,             -f: force to remove write-protected files/directories
    --version,           -V: show software version
    KEEPARGS: [digitY][digitM][digitW][digitD]
    ex: --keep 2Y6M6W7D (2years, 6months, 6weeks, 7days, default)
    $

## Keeping Backups

The rule for keeping backups is best seen by example:

Executing this command:

    $ pdumpfs-clean --keep 7Y6M5W3D /dfs/server_a

Would remove all directories under /dfs/server_a, *except* the following directories:

    years
      2010/01/01
      2011/01/01
      2012/01/01
      2013/01/01
      2014/01/01
      2015/01/01
      2016/01/01
    months
      2016/06/01
      2016/07/01
      2016/08/01
      2016/09/01
      2016/10/01
      2016/11/01
    weeks
      2016/10/09
      2016/10/16
      2016/10/23
      2016/10/30
      2016/11/06
    days
      2016/11/09
      2016/11/10
      2016/11/11
