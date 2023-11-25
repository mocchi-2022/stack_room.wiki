## はじめに
以前、[linear_luminance_colorscale ディスプレイ表示時に輝度勾配が一定になるカラースケール]の記事を書きましたが、２点の誤りがあることが判明しました。
 * ガンマ補正は画像化する直前のタイミングで R、G、B の各チャンネルに掛ける必要があるのに、それより前のタイミングで掛けていた。
 * 画像データを読み込んでグレイスケール変換する際はガンマ変換(EOTF)→RGB値からY値を計算→ガンマ補正(InvEOTF)の手順が必要なのに、「RGB値からY値を計算」しかしていなかった([https://qiita.com/yoya/items/122b93970c190068c752 ガンマ補正のうんちく(yoya様)]を拝見して発覚)。

上記を踏まえて、プログラムを書き直しました。

## 計算方法
まず、xy色度値から、RGB化したときに色飛びしない限界の Y値(Y_nrmed)を求めます。
そして、Y値を 0～1に~~ガンマ補正を掛けながら~~(ここではまだガンマ補正は掛けない)増加させて色を付けていくことでカラースケール化します。このとき、
 * Y_nrmed より値が小さい範囲については、そのまま XYZ → RGB 変換を掛けます。
 * Y_nrmed より値が大きい範囲については、そのまま XYZ → RGB 変換を掛けると RGB値が表示可能な範囲を超えてしまうため、色度を犠牲にして輝度を合わせに行く(段々白くする)処理を入れます。白(255,255,255)と、Y_nrmedのときのRGB値を内挿する処理になっています。
 * 最後にRGB値それぞれに対してガンマ補正を掛けて画像ファイル化します。

画像ファイル出力には、[https://libgd.github.io/ GD Graphics Library]を使ってみました。

## 結果
＜今回＞
![今回](https://github.com/mocchi-2022/stack_room/blob/main/linear_luminance_colorscale/result_take2.png)

＜(参考)前回＞ (グレイスケール画像は今回の修正版で再計算したものです)
![前回](https://github.com/mocchi-2022/stack_room/blob/main/linear_luminance_colorscale/result_grayscale_fixed.png)


前回よりもかなり自然な感じになりました。

## ソース
```

#include "gd.h"

#include <cmath>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <limits>
#include <vector>
#include <map>
#include <algorithm>

// 参考にした URL
// http://fujiwaratko.sakura.ne.jp/infosci/colorspace/colorspace2.html
// https://ja.wikipedia.org/wiki/%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB
// https://qiita.com/mmori3/items/edf4d65327c74f07de93
// https://matrixcalc.org/ja/#%7B%7B0%2e636958,0%2e144617,0%2e168881%7D,%7B0%2e2627,0%2e677998,0%2e0593017%7D,%7B0%2e0,0%2e0280727,1%2e06099%7D%7D%5E%28-1%29
// https://en.wikipedia.org/wiki/Rec._2020
// http://www.jislotz.net/docs/color/20130616.html
// https://www.rit.edu/cos/colorscience/rc_munsell_renotation.php
// https://www.color-sample.com/popular/munsell/
// https://qiita.com/yoya/items/122b93970c190068c752/

// [X]        [R]
// [Y] =  M x [G]
// [Z]        [B]
//
// <sRGB>
//     [0.412391  0.357584  0.180481]
// M = [0.212639  0.715169  0.072192]
//     [0.019331  0.119195  0.950532]
//
//      [ 3.240970 -1.537383 -0.498611]
// M' = [-0.969244  1.875968  0.041555]
//      [ 0.055630 -0.203977  1.056972]

// <BT.2020>
//     [0.636958  0.144617   0.168881]
// M = [0.2627    0.677998   0.0593017]
//     [0.0       0.0280727  1.06099]
//
//      [ 1.716651    -0.3556711   -0.2533652 ]
// M' = [-0.6666839    1.616481     0.01576844]
//      [ 0.01763977  -0.04277043   0.9420987 ]


namespace sRGB {
	double InvEOTF(double v) {
		if (v < 0.0031308) return 12.92 * v;
		return 1.055 * std::pow(v, 1.0 / 2.4) - 0.055;
	}

	double EOTF(double v) {
		if (v < 0.04045) return v / 12.92;
		return std::pow((v + 0.055) / 1.055, 2.4);
	}

	double RGB_to_Y(double r, double g, double b) {
		return 0.212639 * r + 0.715169 * g + 0.072192 * b;
	}

	void XYZ_to_RGB(double X, double Y, double Z, double rgb[3]) {
		rgb[0] = 3.240970 * X + -1.537383 * Y + -0.498611 * Z;
		rgb[1] = -0.969244 * X + 1.875968 * Y + 0.041555 * Z;
		rgb[2] = 0.055630 * X + -0.203977 * Y + 1.056972 * Z;
	}
}

void Yxy_to_XYZ(double Y, double x, double y, double &X, double &Z) {
	X = x * Y / y;
	Z = (1 - x - y) * Y / y;
}


int main(int argc, char *argv[]) {
	double xy_targets[][2] = {
		{0.64  , 0.33},     // sRGB 赤
		{0.30  , 0.60},     // sRGB 緑
		{0.2545,  0.3855}, // マンセル値 7.5Gv9c10(青み掛かった緑) の xy値
		{0.15  , 0.06},     // sRGB 青
		{0.3127, 0.3290},   // 白(D65)
		{-100, -100} // 番兵
	};

	int xy_cnt = 0;
	for (int i = 0; xy_targets[i][0] > -100; ++i) xy_cnt++;

	gdImagePtr img = gdImageCreateTrueColor(512, 32 * xy_cnt);

	for (int k = 0; k < xy_cnt; ++k) {
		double *const xy_target = xy_targets[k];
		std::printf("xy: %f %f\n", xy_target[0], xy_target[1]);

		double rgb_nrm[3] = { 0 }; // rgb各要素の最大値を1に正規化した値
		double Y_nrmed; // rgb に対応するY値
		double Y_nrmed_invg;
		{
			double X, Z;
			Yxy_to_XYZ(1.0, xy_target[0], xy_target[1], X, Z);
			sRGB::XYZ_to_RGB(X, 1.0, Z, rgb_nrm);

			ptrdiff_t max_idx = std::max_element(rgb_nrm, rgb_nrm + 3) - rgb_nrm;

			Y_nrmed = 1.0 / rgb_nrm[max_idx];
			Yxy_to_XYZ(Y_nrmed, xy_target[0], xy_target[1], X, Z);
			sRGB::XYZ_to_RGB(X, Y_nrmed, Z, rgb_nrm);

			// この時点で、 RGB のうちの最大値が 1 に正規化された RGB 値が得られているはず
		}

		std::printf("RGB_nrm: %f %f %f, Y_nrmed:%f\n", rgb_nrm[0], rgb_nrm[1], rgb_nrm[2], Y_nrmed);

#if 1
		{
			for (int j = 32 * k; j < 32 * (k + 1); ++j) {
				for (int i = 0; i < 512; ++i) {
					double Y_i = static_cast<double>(i) / 512.0;
					double rgb[3];
					if (Y_i <= Y_nrmed) {
						double X, Z;
						Yxy_to_XYZ(Y_i, xy_target[0], xy_target[1], X, Z);
						sRGB::XYZ_to_RGB(X, Y_i, Z, rgb);
					} else {
						double t = (Y_i - Y_nrmed) / (1.0 - Y_nrmed);
						for (int h = 0; h < 3; ++h) {
							rgb[h] = rgb_nrm[h] * (1.0 - t) + t;
						}
					}

					// RGB各チャンネルに対してガンマ補正を掛ける。
					for (int h = 0; h < 3; ++h) {
						rgb[h] = sRGB::InvEOTF(rgb[h]);
					}

					auto rgb8bit = [&](double rgb_) {
						double inv_g = rgb_;
						if (inv_g < 0) return 0;
						else if (inv_g > 1) return 255;
						else return static_cast<int>(inv_g * 255.0);
					};
					img->tpixels[j][i] = gdTrueColor(rgb8bit(rgb[0]), rgb8bit(rgb[1]), rgb8bit(rgb[2]));
				}
			}
		}
#else
		// こちらは間違い。ガンマ補正はRGB各チャンネルに実施するもの
		{
			for (int j = 32 * k; j < 32 * (k + 1); ++j) {
				for (int i = 0; i < 512; ++i) {
					double Y_i = sRGB::InvEOTF(static_cast<double>(i) / 512.0);
					double rgb[3];
					if (Y_i <= Y_nrmed) {
						double X, Z;
						Yxy_to_XYZ(Y_i, xy_target[0], xy_target[1], X, Z);
						XYZ_to_RGB(X, Y_i, Z, rgb);
					} else {
						double t = (Y_i - Y_nrmed) / (1.0 - Y_nrmed);
						for (int i = 0; i < 3; ++i) {
							rgb[i] = rgb_nrm[i] * (1.0 - t) + t;
						}
					}
					auto rgb8bit = [&](double rgb_) {
						double inv_g = rgb_;
						if (inv_g < 0) return 0;
						else if (inv_g > 1) return 255;
						else return static_cast<int>(inv_g * 255.0);
					};
					img->tpixels[j][i] = gdTrueColor(rgb8bit(rgb[0]), rgb8bit(rgb[1]), rgb8bit(rgb[2]));
				}
			}
		}
#endif
	}
	gdImageFile(img, "colorbar.png");

	// sRGB でグレースケール化
#if 1
	// 正しくは、ガンマ変換 → グレースケール → ガンマ補正 の手順が必要だった。
	// 参考サイト: https://qiita.com/yoya/items/122b93970c190068c752
	for (int j = 0; j < gdImageSY(img); ++j) {
		for (int i = 0; i < gdImageSX(img); ++i) {
			int &rgb = img->tpixels[j][i];
			double r = gdImageRed(img, rgb);
			double g = gdImageGreen(img, rgb);
			double b = gdImageBlue(img, rgb);
			r = sRGB::EOTF(r / 255.0);
			g = sRGB::EOTF(g / 255.0);
			b = sRGB::EOTF(b / 255.0);
			int gray8 = std::floor(sRGB::InvEOTF(sRGB::RGB_to_Y(r, g, b)) * 255.0);
			if (gray8 > 255) gray8 = 255;
			else if (gray8 < 0) gray8 = 0;
			img->tpixels[j][i] = gdTrueColor(gray8, gray8, gray8);
		}
	}
#elif 0
	// こちらは間違い
	for (int j = 0; j < gdImageSY(img); ++j) {
		for (int i = 0; i < gdImageSX(img); ++i) {
			int &rgb = img->tpixels[j][i];
			int gray8 = sRGB::RGB_to_Y(gdImageRed(img, rgb), gdImageGreen(img, rgb), gdImageBlue(img, rgb));
			img->tpixels[j][i] = gdTrueColor(gray8, gray8, gray8);
		}
	}
#else
	// gd のグレースケール変換は BT.601 のため、 sRGB とは変換式が異なる。
	gdImageGrayScale(img); 
#endif

	gdImageFile(img, "colorbar_grayscaled.png");
	gdImageDestroy(img);

	return 0;
}
```

## 参考サイト
 * [http://fujiwaratko.sakura.ne.jp/infosci/colorspace/colorspace2.html]
 * [https://ja.wikipedia.org/wiki/%E3%82%B0%E3%83%AC%E3%83%BC%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB]
 * [https://qiita.com/mmori3/items/edf4d65327c74f07de93]
 * [https://matrixcalc.org/ja/#%7B%7B0%2e636958,0%2e144617,0%2e168881%7D,%7B0%2e2627,0%2e677998,0%2e0593017%7D,%7B0%2e0,0%2e0280727,1%2e06099%7D%7D%5E%28-1%29]
 * [https://en.wikipedia.org/wiki/Rec._2020]
 * [http://www.jislotz.net/docs/color/20130616.html]
 * [https://www.rit.edu/cos/colorscience/rc_munsell_renotation.php]
 * [https://www.color-sample.com/popular/munsell/]
 * [https://qiita.com/yoya/items/122b93970c190068c752]

