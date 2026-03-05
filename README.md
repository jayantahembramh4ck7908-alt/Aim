-- Free Fire 90% HEADSHOT AimLock v3.0
-- REQUIRES: 1920x1080 Fullscreen | DPI 800 | Sens 92
-- Crosshair exactly center screen

EnablePrimaryMouseButtonEvents(true)

-- Head color RGB ranges (Free Fire enemy heads)
local head_colors = {
    {r={200,255}, g={100,180}, b={80,160}},   -- Skin tone 1
    {r={180,240}, g={120,170}, b={90,150}},    -- Skin tone 2
    {r={210,255}, g={110,160}, b={85,140}}     -- Skin tone 3
}

local aimlock_active = false
local target_locked = false
local lock_strength = 0
local scan_center_x, scan_center_y = 960, 540  -- 1920x1080 center

function OnEvent(event, arg)
    -- Toggle AimLock (Mouse5)
    if event == "MOUSE_BUTTON_PRESSED" and arg == 5 then
        aimlock_active = not aimlock_active
        target_locked = false
        OutputLogMessage("90% AimLock: %s\n", aimlock_active and "ACTIVE" or "OFF")
    end
    
    -- Manual trigger (Mouse4) - instant lock
    if event == "MOUSE_BUTTON_PRESSED" and arg == 4 and aimlock_active then
        ForceLock()
    end
end

function OnDraw()
    if not aimlock_active then return end
    
    if IsMouseButtonPressed(1) and IsMouseButtonPressed(3) then  -- ADS + Fire
        ContinuousAimLock()
    elseif IsMouseButtonPressed(3) then  -- ADS only (scan mode)
        ScanAndPredict()
    end
end

function ContinuousAimLock()
    local closest_head = FindNearestHead()
    
    if closest_head.distance < 250 then  -- Within range
        target_locked = true
        lock_strength = math.min(closest_head.confidence * 1.4, 95)
        
        -- 90% smooth tracking
        local smooth_x = closest_head.x * 0.9 + (scan_center_x - closest_head.x) * 0.1
        local smooth_y = closest_head.y * 0.92 + (scan_center_y - 60 - closest_head.y) * 0.08  -- Head level -60px
        
        -- Human jitter
        smooth_x = smooth_x + math.random(-3,3)
        smooth_y = smooth_y + math.random(-2,1)
        
        MoveMouseRelative(smooth_x - scan_center_x, smooth_y - scan_center_y)
        Sleep(10 + math.random(-2,3))
    else
        target_locked = false
    end
end

function FindNearestHead()
    local best_target = {distance=999, confidence=0, x=0, y=0}
    
    -- Scan 200x150px area around crosshair (head zone)
    for scan_y = scan_center_y - 75, scan_center_y + 75 do
        for scan_x = scan_center_x - 100, scan_center_x + 100 do
            local pixel = GetPixelColor(scan_x, scan_y)
            
            if IsHeadColor(pixel) then
                local dist = math.sqrt((scan_x-scan_center_x)^2 + (scan_y-scan_center_y)^2)
                local conf = CalculateConfidence(pixel)
                
                if dist < best_target.distance and conf > 70 then
                    best_target = {distance=dist, confidence=conf, x=scan_x, y=scan_y}
                end
            end
        end
    end
    
    return best_target
end

function IsHeadColor(pixel)
    local r,g,b = pixel.r, pixel.g, pixel.b
    
    for i=1, #head_colors do
        if r >= head_colors[i].r[1] and r <= head_colors[i].r[2] and
           g >= head_colors[i].g[1] and g <= head_colors[i].g[2] and
           b >= head_colors[i].b[1] and b <= head_colors[i].b[2] then
            return true
        end
    end
    return false
end

function CalculateConfidence(pixel)
    -- Higher saturation = higher confidence
    local r,g,b = pixel.r, pixel.g, pixel.b
    local max_val = math.max(r,g,b)
    local min_val = math.min(r,g,b)
    return (max_val - min_val) * 1.5  -- Skin contrast detection
end

function ForceLock()
    -- Emergency 1-shot headshot lock
    local head = FindNearestHead()
    if head.confidence > 80 then
        MoveMouseRelative(head.x - scan_center_x, head.y - scan_center_y - 55)
        Sleep(50)
        -- Auto-fire pulse
        PressAndReleaseMouseButton(1)
    end
end

function ScanAndPredict()
    -- Predictive scan (pre-fire)
    local predicted = FindNearestHead()
    if predicted.distance < 300 then
        OutputLogMessage("Target @ %dpx (%.0f%%)\n", predicted.distance, predicted.confidence)
        -- Subtle pre-aim
        MoveMouseRelative((predicted.x - scan_center_x)*0.3, (predicted.y - scan_center_y)*0.3)
    end
end
