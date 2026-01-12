async function estimateMeasurements(image) {
  const net = await posenet.load();
  const pose = await net.estimateSinglePose(image);
  const keypoints = pose.keypoints;
  // Calculate height: distance from head to feet (assume standing)
  const heightPx = keypoints[0].position.y - keypoints[16].position.y; // Example indices
  const heightCm = (heightPx / referencePx) * referenceCm; // User provides reference
  // Similarly for waist, etc.
  return { height: heightCm, waist: waistCm };
}
