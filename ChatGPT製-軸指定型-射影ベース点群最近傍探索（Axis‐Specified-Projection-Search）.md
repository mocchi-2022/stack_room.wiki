### ChatGPT製 軸指定型 射影ベース点群最近傍探索（Axis-Specified Projection Search） 
## はじめに
一般に、3D点群に対する最近傍点のクエリには KDTree などの木構造が用いられますが、点群の規模が数百個程度、クエリ回数が1000～10000回程度の場合、木構造の構築コストが相対的に高く、オーバースペックとなることがあります。

このようなケースでは、あらかじめ指定軸方向に点群を射影し、そのスカラー値をソート＋二分探索することで、探索範囲を絞り込むことが可能です。これにより、準備処理時間やメモリ効率を抑えつつ、確実かつ高速なクエリ処理を実現できます。

本ページでは、このような軽量な最近傍探索手法の C++ 実装を紹介します。ChatGPT にコード生成を依頼して作成したもので、軸指定型の射影ベース探索（仮称：Axis-Specified Projection Search）と呼べるかもしれません。

(はじめに、もChatGPTの添削を採用しました。添削前は、過去のrevisionに残ってます)

## アルゴリズム概要
1. 射影軸を示す単位ベクトル dir をユーザが決める。 例えば、点群がX軸方向に沿っているのであれば(1, 0, 0)等
2. すべての点 p_i に対し、スカラー射影値 s_i = dot(p_i, dir) を事前計算
  * (s_i, index) のペアを std::vector に格納し、s_i で std::sort
3. クエリ点 q に対して s_q = dot(q, dir) を計算
4. s_q に最も近い s_i を2分探索で見つけ、候補点 p_k を取得
5. 距離 D1 = distance(q, p_k) を計算
6. s_i の範囲 [s_q - D1, s_q + D1] に含まれる点だけに対して全件距離評価
7. 最も近い点を決定

## C++実装 (CharGPT製)
```
#include <iostream>
#include <vector>
#include <algorithm>
#include <cmath>
#include <limits>

struct Vec3 {
    double x, y, z;

    Vec3 operator-(const Vec3& o) const {
        return {x - o.x, y - o.y, z - o.z};
    }

    double dot(const Vec3& o) const {
        return x * o.x + y * o.y + z * o.z;
    }

    double norm() const {
        return std::sqrt(dot(*this));
    }

    Vec3 normalized() const {
        double n = norm();
        return {x / n, y / n, z / n};
    }

    double distance_to(const Vec3& o) const {
        return (*this - o).norm();
    }
};

struct ProjectedPoint {
    double projection;  // dot(p_i, dir)
    int index;

    bool operator<(const ProjectedPoint& other) const {
        return projection < other.projection;
    }
};

int find_nearest(const std::vector<Vec3>& points, const Vec3& query, const Vec3& dir_normalized) {
    // Step 1: 射影値の計算とソート準備
    std::vector<ProjectedPoint> proj_points;
    for (size_t i = 0; i < points.size(); ++i) {
        double proj = points[i].dot(dir_normalized);
        proj_points.push_back({proj, static_cast<int>(i)});
    }

    std::sort(proj_points.begin(), proj_points.end());

    // Step 2: クエリ点の射影
    double proj_query = query.dot(dir_normalized);

    // Step 3: 2分探索で近いインデックス取得
    auto it = std::lower_bound(proj_points.begin(), proj_points.end(), ProjectedPoint{proj_query, -1});

    // Step 4: 初期最近傍候補を設定
    int nearest_idx = -1;
    double min_dist = std::numeric_limits<double>::max();

    // Step 5: 探索範囲を両方向に拡張
    const double D1_margin = 1e-8; // 小さな誤差許容
    for (int direction : {-1, 1}) {
        auto itr = it;
        while (itr >= proj_points.begin() && itr < proj_points.end()) {
            int idx = itr->index;
            double s_i = itr->projection;

            double diff_proj = std::abs(s_i - proj_query);
            if (diff_proj > min_dist + D1_margin) break;

            double dist = query.distance_to(points[idx]);
            if (dist < min_dist) {
                min_dist = dist;
                nearest_idx = idx;
            }

            if (direction == -1) {
                if (itr == proj_points.begin()) break;
                --itr;
            } else {
                ++itr;
            }
        }
    }

    return nearest_idx; // 最近傍点のインデックス
}
```
依存ライブラリ無しでこれだけの量なので、至ってシンプルと言えると思います。
Vec3クラスはOpenNurbs、mist等の既存ライブラリのものを使えば、更にコード量を減らせますね。
