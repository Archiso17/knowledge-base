# Ffmpeg Setup

```bash
#!/bin/bash
misc() {
	dnf install git bzip2 bzip2-devel gcc g++ autoconf automake cmake freetype-devel libtool make pkgconfig zlib-devel -y
	cd /opt
	mkdir -p /opt/ffmpeg/bin
	git clone https://git.ffmpeg.org/ffmpeg.git ffmpeg_pkgs
}

#NASM
nasm_install() {
	cd /opt/ffmpeg_pkgs
	curl -O -L  https://www.nasm.us/pub/nasm/releasebuilds/3.02rc7/nasm-3.02rc7.tar.bz2
	tar xjvf nasm-3.02rc7.tar.bz2
	cd nasm-3.02rc7
	./autogen.sh
	./configure --prefix=/opt/ffmpeg --bindir=/opt/ffmpeg/bin/
	make
	make install
	update-alternatives --install /usr/bin/nasm nasm /opt/ffmpeg/bin/nasm 1
	#update-alternatives --config nasm
}

#libopus
opus_install() {
	cd /opt/ffmpeg_pkgs
	curl -O -L https://archive.mozilla.org/pub/opus/opus-1.3.1.tar.gz
	tar xzvf opus-1.3.1.tar.gz
	cd opus-1.3.1
	./configure --prefix=/opt/ffmpeg --disable-shared
	make
	make install
}
#libvpx
vpx_install() {
	cd /opt/ffmpeg_pkgs
	git clone --depth 1 https://chromium.googlesource.com/webm/libvpx.git
	cd libvpx
	./configure --prefix=/opt/ffmpeg --disable-examples --disable-unit-tests --enable-vp9-highbitdepth --as=nasm
	make
	make install
}

#ffmpeg
ffmpeg_install() {

	cd /opt/ffmpeg_pkgs
	PATH=/opt/ffmpeg/bin:$PATH PKG_CONFIG_PATH=/opt/ffmpeg/lib/pkgconfig/ ./configure --prefix=/opt/ffmpeg --pkg-config-flags="--static" --extra-cflags="-I/opt/ffmpeg/include" --extra-ldflags="-L/opt/ffmpeg/lib" --extra-libs=-lpthread --extra-libs=-lm --bindir=/opt/ffmpeg/bin --enable-gpl --enable-libvpx --enable-libopus --enable-nonfree 
	make 
	make install
	update-alternatives --install /usr/bin/ffmpeg ffmpeg /opt/ffmpeg/bin/ffmpeg 1
	update-alternatives --install /usr/bin/ffprobe ffprobe /opt/ffmpeg/bin/ffprobe 1
	#update-alternatives --config ffmpeg
}
main() {
	misc
	nasm_install
	opus_install
	vpx_install
	ffmpeg_install
}
main
```
