The gcc ebuilds contained [here](https://github.com/yuyuyak/core-kit/tree/1.0-prime/sys-devel/gcc) (see also notes at bottom of that page) are the missing link to successful cross toolchains in Funtoo.  They are modified from the official tree and work equally well as native or cross gcc ebuilds.  They have additional use flags that only apply when used in cross toolchains, they are ignored for native toolchains.

The 1st step is to install the gcc ebuild of interest in your local portage tree, there are many guides detailing the [steps to create a local portage tree.](https://www.funtoo.org/Local_Overlay)

Next run crossdev --init-target -t YOUR_TUPLE to create the config files and overlay in your local portage tree.

Then go to the overlay directory crossdev created, you will find something like this:

`# ls -l

total 0

lrwxrwxrwx 1 root root 51 Aug 14  2017 binutils -> /var/git/meta-repo/kits/core-kit/sys-devel/binutils

lrwxrwxrwx 1 root root 32 Aug 14  2017 gcc -> /var/git/meta-repo/kits/core-kit/sys-devel/gcc

lrwxrwxrwx 1 root root 43 Aug 14  2017 gdb -> /var/git/meta-repo/kits/nokit/sys-devel/gdb

lrwxrwxrwx 1 root root 47 Aug 14  2017 glibc -> /var/git/meta-repo/kits/core-kit/sys-libs/glibc

lrwxrwxrwx 1 root root 57 Aug 14  2017 linux-headers -> /var/git/meta-repo/kits/core-kit/sys-kernel/linux-headers`

Simply remove the gcc link and replace it like this:

`lrwxrwxrwx 1 root root 32 Aug 14  2017 gcc -> /var/git/<your_repo_name>/sys-devel/gcc`

Now create or add to an existing /etc/portage/bashrc file:

` case ${CATEGORY}/${PN} in

    cross-<tuple>/gcc)

	if [ "${EBUILD_PHASE}" == "postinst" ]; then

        	GCC_VER=$(<tuple>-gcc --version|grep Funtoo|cut -d- -f5|cut -d " " -f3|cut -d ")" -f1)
		rm /usr/<tuple>/etc/localtime 2>&1 >/dev/null
		ln -s /usr/share/zoneinfo/YOUR_LOCAL_TIMEZONE /usr/<tuple>/etc/localtime
		rm /usr/<tuple>/lib/libstdc*
		ln -s /usr/lib/gcc/<tuple>/$GCC_VER/libstdc* /usr/<tuple>/lib/
		STRING='SEARCH_DIRS_MASK="/usr/<tuple> '
		for DIR in /usr/lib/gcc/<tuple>/*; do
			STRING+="$DIR "
		done
		for DIR in /usr/lib64/gcc/<tuple>/*; do
			STRING+="$DIR "
		done
		STRING=${STRING%?}
		STRING+='"' 
		echo $STRING>/etc/revdep-rebuild/05<tuple>
	fi
	;;
 esac `

Of course, don't forget to change all instance of TUPLE to YOUR_TUPLE, YOUR_LOCAL_TIMEZONE appropriately.  And be sure to add the fpu use flag for your device in /etc/portage/package.use/TUPLE.use.  Note that crossdev itself creates a TUPLE file there, name yours TUPLE.use and there is no conflict.

That's it, now you're ready to create your toolchain with crossdev.

Two final notes.  It is no longer necessary to patch binutils-config, it's been fixed upstream.  And although I 
haven't tried lately, the latest crossdev that works for me in Funtoo is 20151026-r1.  You can find it here:

https://gitweb.gentoo.org/repo/gentoo.git/tree/sys-devel/crossdev/crossdev-20151026-r1.ebuild?id=8e8c1029dcdbc71acd8a50b5c43ed22ad6b92411