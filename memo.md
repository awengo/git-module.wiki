```
////////////////////////////////////////
// Use for gitgo
////////////////////////////////////////

// CommitExt CommitExt
type CommitExt struct {
	ID             string
	AuthorName     string
	AuthorEmail    string
	CommitterName  string
	CommitterEmail string
	Parents        string
	Comment        string
	CreateAt       uint
}

type DiffBlob struct {
	CurrentBlobID string
	RecentBlobID  string
	BlobType      uint8
}

type CommitBlob struct {
	BlobID       string
	FileFullName string
	FileSize     uint
}

func (repo *Repository) GetBranchCommits(name string) ([]CommitExt, error) {
	commits := []CommitExt{}

	stdout, err := NewCommand("log", "--pretty=format:%H%x09%P%x09%an%x09%ae%x09%cn%x09%ce%x09%cd%x09%s", "-r", name).RunInDir(repo.Path)
	if err != nil {
		return commits, err
	}

	for _, v := range regexp.MustCompile("\r\n|\n\r|\n|\r").Split(stdout, -1) {
		c := regexp.MustCompile("\t").Split(v, -1)

		// TODO len(c) != 8

		var ca uint
		t, err := time.Parse("Mon Jan _2 15:04:05 2006 -0700", c[6])
		if err == nil {
			ca = uint(t.Unix())
		}

		commit := CommitExt{ID: c[0], Parents: c[1], AuthorName: c[2], AuthorEmail: c[3], CommitterName: c[4], CommitterEmail: c[5], Comment: c[7], CreateAt: ca}

		commits = append(commits, commit)
	}

	return commits, nil
}

func (repo *Repository) GetCommitDiffBlobs(id string) ([]DiffBlob, error) {
	var blobType = map[string]byte{
		"X": 0,
		"A": 1,
		"C": 2,
		"D": 3,
		"M": 4,
		"R": 5,
		"T": 6,
		"U": 7,
		"B": 8,
	}

	blobs := []DiffBlob{}

	stdout, err := NewCommand("diff-tree", "--pretty=format:", id).RunInDir(repo.Path)
	if err != nil {
		return blobs, err
	}

	stdout = strings.TrimSpace(stdout)
	for _, v := range regexp.MustCompile("\r\n|\n\r|\n|\r").Split(stdout, -1) {
		v = strings.TrimSpace(v)
		if v != "" {
			b := regexp.MustCompile("\t").Split(v, -1)
			c := regexp.MustCompile(" ").Split(b[0], -1)

			blog := DiffBlob{CurrentBlobID: c[3], RecentBlobID: c[2], BlobType: blobType[c[4]]}
			blobs = append(blobs, blog)

		}
	}

	return blobs, nil
}

func (repo *Repository) GetCommitBlobs(id string) ([]CommitBlob, error) {
	blobs := []CommitBlob{}

	stdout, err := NewCommand("ls-tree", "--full-tre", "-r", "-l", id).RunInDir(repo.Path)
	if err != nil {
		return blobs, err
	}

	stdout = strings.TrimSpace(stdout)
	for _, v := range regexp.MustCompile("\r\n|\n\r|\n|\r").Split(stdout, -1) {

		b := regexp.MustCompile("\t").Split(v, -1)
		c := regexp.MustCompile(`[\s\p{Zs}]{2,}`).ReplaceAllString(b[0], " ")

		d := regexp.MustCompile(" ").Split(c, -1)

		// File size to int
		i, _ := strconv.Atoi(d[3])

		blob := CommitBlob{BlobID: d[2], FileFullName: b[1], FileSize: uint(i)}
		blobs = append(blobs, blob)

	}
	//	logger.Println(blobs)

	return blobs, nil
}
```
