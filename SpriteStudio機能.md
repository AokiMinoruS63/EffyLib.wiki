![ssbp](https://user-images.githubusercontent.com/85022461/177032345-9b9f096a-08a6-4259-be34-9e2b9d29fa26.gif)

```C++
/**
 * @file MainContent.cpp
 * @brief 全プラットフォーム共通で行う処理のルート部分.
 */

#include "MainContent.h"

#ifdef EMSCRIPTEN
#include <emscripten.h>
#endif

// SpriteStudioのアクセスハンドル
int handle;
// SpriteStudioのパーツ情報取得構造体
SpriteStudioResult result;
// SpriteStudioの武器が変更されていたら**true**
bool weapon_change = false;

MainContent::MainContent() {
	setGraphMode(getScreenWidthWithPartition(), getScreenHeightWithPartition(), 32);
	if (init() == kErrorCode) {
		return;
	}
	touchMgr_ = new TouchMgr();
	// ハンドルを生成する
	handle = SpriteStudio::Player::add("Components/SpriteStudio/sprite_studio_test.ssbp");
	// アニメーションを再生する
	SpriteStudio::Player::play(handle, "unit/anime");
	// 表示位置を設定
	SpriteStudio::Player::setPosition(handle, 300, 300);
	// スケール設定
	SpriteStudio::Player::setScale(handle, 0.5f, 0.5f);
	// 回転を設定
	SpriteStudio::Player::setRotation(handle, 0.0f, 0.0f, 0.0f);
	// 透明度を設定
	SpriteStudio::Player::setAlpha(handle, 1.0);
	// 反転を設定
	SpriteStudio::Player::setFlip(handle, false, false);

	setDrawScreen(ScreenState::kBack);
}

MainContent::~MainContent() {
	// インスタンスを解放する
	SpriteStudio::Player::remove(handle);
}

void MainContent::run() {
	const int width = getScreenWidth();
	const int height = getScreenHeight();
	clearDrawScreen();

	// タッチ計算
	touchMgr_->calc();
	// タッチ情報取得
	touch_t touch = touchMgr_->get();

	// SpriteStudio計算

	// 更新
	SpriteStudio::Player::update(handle, 1.0f / 60.0f);

	//パーツ情報取得
	SpriteStudio::Player::getPartState(handle, result, "body");
	// フレーム番号を取得
	int frame_no = SpriteStudio::Player::getFrameNo(handle);
	int max_frame = SpriteStudio::Player::getMaxFrame(handle);

	int part_num = SpriteStudio::Player::getPartsCount(handle);
	
	// ループの終端まで行っていたら最初から始める
	if (frame_no >= max_frame) {
		frame_no = 0;
		SpriteStudio::Player::setFrameNo(handle, frame_no);
	}
	// タッチしていたら武器を変える
	if(touch.status == TouchStatus::kJustTouch) {
		SpriteStudio::Player::setPartCell(handle, "weapon_1", "sprite_studio_test", weapon_change ? "weapon_1" : "weapon_2");
		weapon_change = weapon_change ? false : true;
	}
	// 描画
	SpriteStudio::Player::draw(handle);

	//取得座用の表示
	drawFormatString(100, 120, Color::kWhite, "body = x:%f y:%f", result.x, result.y);
	drawFormatString(100, 150, Color::kWhite, "frame = %d / %d", frame_no, max_frame);

	// パーツ名描画
	drawString(100, 180, "パーツ名", Color::kWhite);
	for(int i = 0; i < part_num; i++) {
		drawFormatString(100, 210 + 20 * i, Color::kWhite, SpriteStudio::Player::getPartName(handle, i));
	}

	// タッチ画像描画
	int circle_color = ( touch.status != TouchStatus::kNoTouch && touch.status != TouchStatus::kJustRelease) ? Color::kYellow : Color::kRed;
	drawCircle(touch.x, touch.y, 5, circle_color);

	screenFrip();
}

```